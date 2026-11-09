# What changed in extraction, and after the security review

claim-seal was extracted from a private composer that writes short sourced briefs and checks
every one before a reader sees it. The method, the judge prompts and the defaults are the ones
that composer runs in production; [what changed in extraction](#what-changed-in-extraction) and
[after the security review](#what-changed-after-the-security-review) is listed below (the prompts
now also wrap source text as data, so they are no longer word for word the composer's).

## What changed in extraction

The checking logic is the composer's. Its deployment flags became keyword arguments; its source
registry became the plain sources format above; private identifiers were removed. Behaviour
changes, each covered by a test: a `supported` or `partial` verdict paired with the relation
`contradicts` is recorded `unsupported` (claim and evidence rows, the override named);
every relation word is read by one shared reader (trimmed, with a list of synonyms) at the
claim guard, the evidence pass, the per-sentence intake and the page views, and an unknown word
the judge uses for a sentence is "can't tell" instead of being dropped; the attribution-overclaim
check is new; `judge()` returns an annotated copy
instead of editing its input; source digests are taken when sources are handed in rather than
by an HTTP fetcher. The composer's title-lineage checks for specific feed formats, its service
checkpoints and its per-call usage telemetry are not included.

## What changed after the security review

Before the first public release, an independent security review found five high and four medium
problems. Each fix below has a test that failed before it (`tests/test_security_findings.py`).
How to report a new one: [SECURITY.md](../SECURITY.md).

- **The model endpoint must be https.** `OpenAICompatible` refuses an `http://` (or any other
  non-https) base URL, a URL with no host, and a URL carrying a user name or password, before the
  key is read. Loopback http needs `allow_insecure_loopback=True` in code.
- **Redirects are refused.** The adapter used to follow a redirect and send the `Authorization`
  header to the new address, even another host. It now refuses every redirect (same host
  included), and the key is set as a header urllib never copies onto a redirected request.
- **Public support needs a located passage.** Before, the sealed evidence row already said
  `unresolved` for a `supported` verdict with no located passage, but the claim's verdict in
  `result["brief"]`, the counts, `result["status"]` and `line_states()` still said supported (or
  `ok`). Now all of them say `unresolved`, with `verdict_override` rule `support-not-located`, so
  a page can no longer show model-only support. With `--no-evidence` no claim is `supported`.
  `verify()` (the lower-level step under `judge()`) applies the same gate; `gate_support=False`
  returns the raw model reading, for tests of the parser only.
- **Evidence completion is disabled.** With `completion=True` a `partial` claim could become
  `supported-completed` by gaining a citation after the evidence record was sealed: that citation
  had no evidence row, no located passage and no place in the seal, and the seal still verified.
  `judge(completion=True)`, `verify(completion=True)` and `--completion` now refuse
  (`CompletionDisabled`, CLI exit 2) until the added citation is bound and sealed like every other.
  It was off by default, so default results do not change.
- **Source text is wrapped as data in every prompt.** Before, source text sat in the judge's one
  instruction message with nothing marking where it began or ended. Now every judge and
  completion prompt opens with a rule (`claim_seal.prompts.SOURCE_DATA_RULE`) that source text is
  data and must never be followed; everything a source controls (its id, the item's title and
  text, the evidence window) sits in its own `<<<LABEL BEGIN>>>` / `<<<LABEL END>>>` block, with
  every `<<<` and `>>>` inside it replaced (by `‹‹‹` and `›››`) so a source cannot close its block
  or forge one. Outside the blocks there are only the library's own words and generated numbers,
  plus the writer's claim and supporting sentences, each flattened to one line with markers
  replaced, so no text can start a `CLAIM n:` line of its own. On the whole-brief path a claim
  number answered twice is rejected and that claim is `unchecked` (it used to take the last
  answer), as the per-claim path already did; `OpenAICompatible` also
  sends the rule as a system message and asks for a JSON object reply (`json_mode=False` turns
  that off for an endpoint that rejects it); `ReplayJudge` reads only the instruction part, so a
  `CLAIM n:` line inside a source is not a claim. The prompts therefore differ from the
  composer's, and a quote that crosses a replaced `<<<` or `>>>` is not located (it fails
  closed). Injection test cases: role markers, fake JSON, override commands, requests to copy
  another source, forged end markers, fake claim blocks, through the source text, body, title,
  id, label and URL, and through the writer's own sentences. The limit is in
  [What it does not do](../README.md#what-it-does-not-do).
- **Inputs and replies have ceilings.** A 10,000-deep JSON array in a brief used to crash the CLI
  with a `RecursionError` traceback; a source of any size was accepted; a model reply was read
  whole. Now the ceilings in [Limits](reference.md#api) apply, each refusal names the ceiling, and the CLI
  exits 2. A deeply nested model answer is malformed output, never a crash.
- **`--out` no longer overwrites or follows symlinks.** It used to replace any file, including
  the target of a symlink. It now creates a new file only, `--force` replaces an existing
  regular file, and a symlink is refused even with `--force` (`claim_seal/output.py`, also used
  by `examples/tamper.py`).
- **Forgiving span matching no longer crashes on Unicode.** A character that NFKC expands (the
  ligature `ﬁ`, `İ` under lower-casing) used to shift every later offset, and near the end of a
  sentence raised `IndexError`, aborting the check. Each emitted code point now maps back to its
  own original character, so the stored quote is always the right slice of the writing; an
  unexpected failure in that matching drops the span with the reason `span_normalization_failed`.
- **Supply chain.** [SECURITY.md](../SECURITY.md) says how to report a vulnerability privately and
  which versions get fixes. The build requirement is pinned (`setuptools==84.2.1`, was
  `setuptools>=61`), the license is the SPDX expression `MIT` with `LICENSE` as its file, and
  the CI workflow pins each GitHub Action to a commit SHA, runs with `contents: read` only and
  does not keep the checkout token. CI also runs `tools/build_check.sh`: it builds the sdist and
  wheel with the build requirement pinned by hash (`tools/build-requirements.txt`), installs the
  wheel into an empty venv with no index, runs the demo with the installed `claim-seal` command
  and prints the artifacts' SHA-256 sums. A CodeQL workflow analyses the Python code. The steps
  that are repository settings or signatures (private vulnerability reporting, secret scanning
  and push protection, signed tags, attestations) are mine to do, listed with the receipt for
  each in [RELEASING.md](../RELEASING.md); none of them is claimed as done here.
