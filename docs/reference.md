# Reference: install, API, CLI, demo and tests

## Install

Nothing to install for the library, tests or demo: run from the repository root. To get the
`claim-seal` command: `python3 -m venv .venv && .venv/bin/pip install -e .` There are no runtime
dependencies; the build itself uses one pinned version, `setuptools==84.2.1` (`pyproject.toml`).

## API

```python
from claim_seal import resolve, judge, seal, verify_seal, goes_further, line_states
from claim_seal.adapters import ReplayJudge, OpenAICompatible

report = resolve(brief, sources)                  # pass 1 only, no model
result = judge(brief, sources, model=OpenAICompatible(model="your-model"))
result["status"]                                  # ok / unsupported / unresolved / partly-checked / verifier-error
result["brief"]                                   # annotated copy: every claim has "verification"
result["claim_evidence"]                          # the sealed record
verify_seal(result["claim_evidence"])             # True
goes_further("suggests")                          # "goes further"
line_states(result["brief"])                      # what a page may print, line by line
```

`model` is any callable `prompt -> text`; if it accepts a `timeout` keyword it gets the remaining
budget. Return `claim_seal.ModelText(text, model="name")` to record which model actually answered.

`judge()` options (defaults are the composer's production settings): `sharded=True` (one call per
claim; required for per-sentence relations), `spans=True`, `local_placement=True`,
`evidence=True`, `completion=False`, `locating_quote=False`, `pool_size=2`, `claim_deadline_s=120`,
`first_pass=None` (the optional [Jev first pass](jev-first-pass.md), off; shadow when on).
`completion=True` (try one more source item for a `partial` claim) is **disabled in this
release** and raises `CompletionDisabled`: the citation it added sat outside the sealed record.

Also: `resolve_only()` (pass 1 for writing that exaggerates on purpose: verdicts `cites-real` or
`unresolved`, never `supported`), `capture_sources()`, `source_lineage()`, `seal()`,
`seal_problem()`, `derive_coarse_relation()`, `line_rule()`.

**Inputs.** A brief: `{"items": [{"insight": "...", "why_it_matters": "...", "detail": ["..."],
"sources": [{"id": "source-id", "ref": "cited title"}], "analysis": [...]}], "connection": {...}}`.
A lone value where a list is expected is read as a one-element list, never split: a string
`detail` is one detail sentence (`"detail": "..."` reads as `["..."]`, so its span field is
`detail[0]`), and a single object in `items`, `sources` or `analysis` is a list of one. Every
entry point applies this rule (`shape_brief()`); `judge()` returns the brief in that list shape.
Missing, `null` and `[]` mean no value (and `""` means no detail). Every other shape with no safe
reading raises `BriefError` naming the field, for one reason: content would be invented, or
dropped without being seen. That covers a `detail` that is an object, a number or a boolean
(`0`, `false` and `{}` included) or a `detail` entry that is not a string; `items`/`sources`/
`analysis` that are a string, a number or a boolean; an item, citation or analysis statement
that is not an object (a string statement has no sources, so it would be dropped unseen, alone
or inside a list); a `connection` that is not one object; and, so that no claim or citation is
invented, an item, statement or connection with no claim text (`text`, `insight` or
`headline`) and a citation with no source `id`. So `{}` and `[{}]` in `items`, `sources` or
`analysis` are refused alike rather than read as an empty claim or citation (a citation that
names its source but no title is kept, and pass 1 reports it unresolved). A non-empty `connection` list is
refused, a list of one included: the rule wraps a lone value into a list, never the reverse.
Sources: `{"source-id": {"label": "...", "items": [{"title": "...", "text": "...", "url": "...",
"body": "...", "retrieved_at": "..."}]}}`. A citation names an item by title; pass 2 reads title
and text (first 700 characters); `body` is the full captured document evidence is quoted from
(defaults to `text`). See `examples/`.

**Limits.** Every input is read under fixed ceilings (`claim_seal/limits.py`), and anything over
one is refused with `InputTooLarge` (the CLI prints `refused:` or `cannot read input:` and exits 2)
before any model call: an input file over 64 MiB (checked before it is decoded), JSON that is not
UTF-8 or is nested more than 64 levels deep or holds more than 2,000,000 values, more than 5,000
claims or 50,000 citations or 50,000 source items, one source body over 16 MiB, all bodies
together over 64 MiB. A model endpoint's HTTP reply over 8 MiB is refused unread, and a reply that
is not JSON is an `AdapterError`; model text over 256,000 characters, or nested too deeply to
decode, is treated as malformed output (that claim is `unchecked`). The ceilings are module
attributes, read at call time, so a trusted, larger workload can raise them.

## CLI

```
python3 -m claim_seal check claims.json sources.json --judge replay:answers.json --out result.json
python3 -m claim_seal check claims.json sources.json --judge openai:MODEL_NAME
python3 -m claim_seal check claims.json sources.json          # pass 1 only
python3 -m claim_seal verify-seal result.json                 # exit 0 ok, 1 fail, 2 nothing
```

Options: `--whole-brief`, `--no-spans`, `--no-local-placement`, `--no-evidence`, `--completion`
(disabled in this release: refused with exit 2),
`--pool N`, `--deadline S`, `--force`, `--jev`, `--jev-threshold T` and `--jev-decide ANSWERS`
(the optional [Jev first pass](jev-first-pass.md), shadow unless `--jev-decide` is given;
refused with `--no-evidence`).

`--out` creates a new file (mode 0600 before your umask) and refuses, with exit 2 and before the
check runs, a path that already exists. `--force` lets it replace an existing regular file. A
symlink is always refused, with or without `--force`, and so is a directory or any other
non-regular file. Only the last path component is protected from links; the directories leading
to it are yours to choose. `examples/tamper.py` writes the same way.

## Demo (offline)

`examples/` holds three short self-written source texts about an invented town, a brief with one
claim of each kind (stated, step beyond, contradicted, fabricated citation, and a sentence that
attributes to its source more than the source says, flagged as an attribution overclaim) and
recorded judge answers. The replay adapter returns those answers; it does not judge. Everything
after the answers (resolution, span checks, evidence location, line states, the attribution
check, the seal) runs for real.

```
d=$(mktemp -d)                                                  # --out never overwrites
python3 -m claim_seal check examples/brief.json examples/sources.json \
    --judge replay:examples/replay-answers.json --out "$d/result.json"
python3 -m claim_seal verify-seal "$d/result.json"                         # OK
python3 examples/tamper.py "$d/result.json" "$d/tampered.json" upgrade
python3 -m claim_seal verify-seal "$d/tampered.json"                       # CHAIN FAIL
```

The expected output is `examples/demo-output.txt`. With a real model, using any OpenAI-compatible
endpoint (the key is read from the environment at call time, never stored):

```
export OPENAI_API_KEY=...                          # or pass api_key_env= in code
export CLAIM_SEAL_BASE_URL=https://api.openai.com/v1   # optional; any compatible https endpoint
python3 -m claim_seal check examples/brief.json examples/sources.json --judge openai:MODEL_NAME
```

The endpoint must be `https://` with a host and no `user:password@` part; anything else is
refused when the adapter is built, before the key is read. Plain `http://` is accepted only to a
loopback address (`127.0.0.1`, `::1`, `localhost`) and only when code passes
`OpenAICompatible(allow_insecure_loopback=True)`; no environment variable can turn that on.
Redirects are never followed on a call that carries the key: a 3xx answer from the endpoint is an
error naming the redirect, so set the final endpoint URL directly.

A real model will not reproduce the recorded answers word for word.

## Tests

```
python3 -m unittest discover -s tests -t tests
python3 tools/scan_private.py        # generic checks: server paths, key/token and id shapes
CLAIM_SEAL_DENYLIST=/path/outside/the/repo.txt python3 tools/scan_private.py   # plus your own terms
python3 tools/scan_private.py --history                                       # every past commit too
sh tools/ci.sh                       # both, plus the demo
sh tools/build_check.sh              # build, clean install and demo of the wheel (needs network once)
```
