# claim-seal

**claim-seal checks whether each claim in a piece of writing is backed by the source it cites, then seals the result so a later edit shows.** It is for people who write or publish short sourced pieces, by hand or with an AI, and want to know which claims go further than their sources.

<p align="center"><img src="docs/readme/how-it-works.png" width="860" alt="Drawing: how claim-seal works, as six stations on one bench. 1 Text + sources: writing whose claims cite sources by title, plus the sources, each fingerprinted with SHA-256. 2 Pass 1, find: plain code, no model; each cited title must match a source you gave, otherwise unresolved. 3 Pass 2, support: one model call per claim, supported, partial or unsupported; a quote is kept only if found exactly. 4 Each sentence: marked against each source as says what it says, goes further, contradicts, or unrated. 5 The seal: one row per claim per citation, chained by hash, so editing a row fails the check. 6 Not sealed: claim verdicts and reasons, sentence labels, overclaim flags, rule ids."></p>

It does not stop at "does the source exist." For each sentence it asks one more thing: does the source say this, does the sentence go further than the source, or does the source contradict it?

## Try it (no key, no install)

You need Git and Python 3.10 or newer on macOS or Linux. The demo installs nothing:

```sh
git clone https://github.com/lensmith-ai/claim-seal.git
cd claim-seal
d=$(mktemp -d)
python3 -m claim_seal check examples/brief.json examples/sources.json \
    --judge replay:examples/replay-answers.json --out "$d/result.json"
python3 -m claim_seal verify-seal "$d/result.json"                  # OK
python3 examples/tamper.py "$d/result.json" "$d/tampered.json" upgrade
python3 -m claim_seal verify-seal "$d/tampered.json"                # CHAIN FAIL
```

The demo replays recorded judge answers about an invented town. Everything after the answers runs for real: matching titles, finding quotes, marking sentences and sealing. The output you should see is in `examples/demo-output.txt`.

## Use it on your own writing

To get the `claim-seal` command, use a virtual environment. There are no runtime dependencies. claim-seal is not on PyPI: install it from a clone, as below, or from the wheel on the [releases page](https://github.com/lensmith-ai/claim-seal/releases).

```sh
python3 -m venv .venv && .venv/bin/pip install -e .
```

Then point it at your writing and your sources. `examples/brief.json` and `examples/sources.json` show the two file shapes. The model can be any OpenAI-compatible https endpoint. By default it calls `api.openai.com`. To use another endpoint, set `CLAIM_SEAL_BASE_URL`. The key is read from the environment and never stored.

```sh
export OPENAI_API_KEY=...
python3 -m claim_seal check claims.json sources.json --judge openai:MODEL_NAME --out result.json
python3 -m claim_seal verify-seal result.json     # exit 0 ok, 1 fail, 2 nothing to check
```

Or from Python:

```python
from claim_seal import judge, verify_seal
from claim_seal.adapters import OpenAICompatible

result = judge(brief, sources, model=OpenAICompatible(model="your-model"))
result["status"]                          # ok / unsupported / unresolved / partly-checked / verifier-error
verify_seal(result["claim_evidence"])     # True
```

Input formats, every option, size limits and the other functions are in [docs/reference.md](docs/reference.md).

## How it works

1. **Find (plain code, no model).** Each cited title must match a source you gave it. If it does not, the citation is `unresolved`, and no model is asked.
2. **Support (one model call per claim).** The model says `supported`, `partial` or `unsupported`, and quotes the passage. Code then checks what it said. A quote is kept only if it is found exactly in the source. A "supported" with no located passage is recorded as `unresolved`.
3. **Mark each sentence.** Against its source, a sentence is marked **says** (the source states it), **goes further** (a step beyond, such as implies or suggests), **contradicts**, or **unrated**. A model reads the meaning. It does not search for verbs. One small check does match words: it flags a sentence that says "the report states" when the source only implies. That flag never changes a verdict.
4. **Seal.** One row per claim per citation, holding where the passage sits and its SHA-256 digest, never the text. The rows are chained by hash. Edit a row and `verify-seal` fails.

The long version, with the relation words and how "contradicts wins": [docs/how-it-works.md](docs/how-it-works.md).

## Why I made it

I use AI to write short briefs from articles. The claims that worry me are not the wrong ones. They are the plausible ones. The source hints at something, and the brief says the source states it.

claim-seal marks that step. Since 2026-10-25, every brief my briefing tool writes is also run through it, beside the checker it was taken out of. That checker still decides what the reader sees. On the first 5 briefs (as of 2026-10-26), the two agreed on 30 of 30 claim verdicts. The test replayed the same model answers through both, so it compares code, not judgement.

Two things I learned:

- A model's "supported" means little without the quote. If claim-seal cannot find the quoted passage in the source, it records the claim as unresolved, not supported.
- Even a found quote proves only that the passage exists. It does not prove the passage backs the claim. That part is still a model's reading, so claim-seal says so.

## What it does not do

- **It does not prove anything true.** It checks the sources you gave it. A claim that a wrong source supports still passes.
- **The judge is a model and can be wrong.** The code keeps it honest where it can. A quote must match, and a failed call is "unchecked," never a pass. Code cannot make the reading correct.
- **A source can try to steer the judge, and may succeed.** Source text is wrapped as data, and the judge is told never to follow it. That lowers the odds. It does not remove them.
- **The seal is not a signature.** It is an unkeyed hash chain. It shows an edit only if you also keep version history, or publish the seal value somewhere you do not control alone. It covers the evidence rows. It does not cover the claim verdicts, sentence labels or overclaim flags.

More: [docs/limits.md](docs/limits.md) and [what the seal covers](docs/how-it-works.md#the-seal-and-its-limits).

## Cost

claim-seal is free. It makes one model call per claim, so the cost is your model's price for that many calls. Pass 1 and the seal are plain code and cost nothing. The optional Jev pass (next section) adds one request per cited source to a different service.

## Jev first pass (optional, off by default)

You can also put each claim to Jev, a small classifier on OpenRouter's decisions endpoint. In shadow mode Jev decides nothing. Its answers are recorded next to the judge's, with a count of where they agree.

I do not recommend letting it decide for writing with many "partial" claims. On 140 real claims, every one of the 25 times Jev was confident and disagreed with claim-seal, claim-seal had said "partial" and Jev said the source supports it. On 200 human-labelled pairs it did well: 164 right, against 160 for the judge. Both measurements and every setting are in [docs/jev-first-pass.md](docs/jev-first-pass.md).

## Security and privacy

- **Your text leaves your machine.** The claims and the source text go to the model endpoint you choose, and to OpenRouter if you turn Jev on. claim-seal sends nothing anywhere else.
- **Your key stays in the environment.** It is read when a call is made and is never stored, logged or written into a result.
- The endpoint must be https. Redirects are refused, so the key is never sent to a new address. Inputs and model replies have size limits. `--out` will not overwrite a file unless you pass `--force`, and it will not follow a symlink.
- Before the first public release, an AI security review found five high and four medium problems. All are fixed, each with a test that failed first. The list is in [docs/security-review.md](docs/security-review.md).
- To report a problem privately, use GitHub's "Report a vulnerability" button. If the button is missing, open an issue titled "Security contact request" with no details in it. More in [SECURITY.md](SECURITY.md).

## How this was built

I designed claim-seal and I decide what it does. I did not write the code by hand. My team of AI agents did: Sal, which runs on Hermes, and my agent command center, which uses several models, including Claude and OpenAI's Codex and GPT models.

I have not read every line of the code. I do review what it does and how it behaves, and I use it on my own briefs, clicking through to the cited sources to see that the claims are really there.

Here is what guards it, in place of me reading the code:

- **379 automated tests.** Run them with `python3 -m unittest discover -s tests -t tests`.
- **`tools/ci.sh`**, which runs the tests, a scan for private paths, keys and ids, and the offline demo. GitHub runs it on Python 3.10 and 3.12, and builds the package from a clean checkout.
- **A CodeQL scan** on every push (`.github/workflows/codeql.yml`).
- **An AI security review** before the first public release. Each problem it found was fixed with a test.

I did not check the parts that depend on repository settings and signatures, such as private vulnerability reporting and signed tags. [RELEASING.md](RELEASING.md) lists each one with the receipt that shows it is done. The longer account is in [docs/how-it-was-built.md](docs/how-it-was-built.md).

Treat claim-seal as a working experiment. If something looks wrong, open an issue.

## Related work

**Mole** ([github.com/lajosdeme/mole](https://github.com/lajosdeme/mole), Apache-2.0) is a deep-research agent. It discards any quote it cannot find word for word in the page it came from, and it rechecks its claims against their sources. claim-seal is not a research agent. It checks text that any tool or person wrote, marks each sentence as saying what its source says, going further or contradicting it, and seals the evidence rows behind each verdict.

**SemanticCite** (Haan, [arXiv 2511.16198](https://arxiv.org/abs/2511.16198)) checks each citation against the full text of the cited work and sorts it into four classes: Supported, Partially Supported, Unsupported and Uncertain. It publishes tuned small open-source models and a labelled set of over 1,000 citations. claim-seal's claim verdicts are similar in kind. It adds the sentence-level goes-further marking and the sealed evidence rows, and it brings no model or labelled set of its own.

## Where it came from

claim-seal was taken out of a private composer that writes short sourced briefs and checks every one before a reader sees it. The method and the defaults are the ones that composer runs. What changed in extraction is in [docs/security-review.md](docs/security-review.md#what-changed-in-extraction). [Lensmith Composer](https://github.com/lensmith-ai/composer) uses claim-seal.

## Tests, contributing, licence

```sh
python3 -m unittest discover -s tests -t tests
sh tools/ci.sh        # the tests, the private-string scan and the demo
```

Found a bug or a wrong result? Open an issue ([CONTRIBUTING.md](CONTRIBUTING.md)). I do not merge pull requests, because I cannot review code line by line and would rather not take changes I cannot check. If you have a fix, describe it in an issue. The release steps are in [RELEASING.md](RELEASING.md).

MIT licensed. See [LICENSE](LICENSE).

## Docs

| If you want | Read |
|---|---|
| the long how-it-works, the relation words, the seal | [docs/how-it-works.md](docs/how-it-works.md) |
| every option, input format, limit and CLI flag | [docs/reference.md](docs/reference.md) |
| the full list of limits | [docs/limits.md](docs/limits.md) |
| the optional Jev first pass and its numbers | [docs/jev-first-pass.md](docs/jev-first-pass.md) |
| the extraction changes and the security review | [docs/security-review.md](docs/security-review.md) |
| what has and has not been checked | [docs/how-it-was-built.md](docs/how-it-was-built.md) |
