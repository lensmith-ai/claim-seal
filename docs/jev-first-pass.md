# Jev first pass (optional)

Off by default. When you turn it on, each checkable claim is also put to Jev, a small classifier
served on OpenRouter's decisions endpoint, once per cited source: does this source support the
claim, contradict it, or say nothing about it? Jev answers with one of the three and a probability.

**Use it in shadow mode.** Turned on with no other setting, Jev decides nothing: the judge
decides every claim exactly as before, and Jev's answers are recorded beside the judge's, with a
count of where they agree. That is the recommended use. Letting Jev decide claims instead of the
judge is possible (`decide`, below) but is not recommended for writing in which many claims go a
step beyond their sources: Jev has no "partial" answer, and on real briefs it called many claims
"supports" that the judge called partial (numbers below).

```python
from claim_seal import judge, JevFirstPass
result = judge(brief, sources, model, first_pass=JevFirstPass())     # shadow
result = judge(brief, sources, model, first_pass="env")              # on only when CLAIM_SEAL_JEV=on
result["verification"]["first_pass"]["compared_with_judge"]          # where Jev and the judge agree
```

```
export OPENROUTER_API_KEY=...
python3 -m claim_seal check claims.json sources.json --judge openai:MODEL_NAME --jev
```

**What is recorded.** Each checked claim's `verification.decided_by`: who decided (`judge`, `jev`,
or `none` for a claim no model could check), why (`shadow`, `below-threshold`,
`citations-disagree`, `class-not-deciding`, `no-window`, or `fallback:` plus the failure), Jev's
claim-level answer when every cited source got a confident, consistent answer (`jev_choice`),
claim-seal's own reading of the claim (`claim_seal_reading`), and per cited source Jev's choice,
probability (P of the choice it gave, from the reply's own `probabilities`; the reply's `confidence`
field is kept beside it, see below), the model id that answered, cost and latency. Each sealed row holds a `decider` block
with the path, mode, Jev's answers and the model ids, so a later edit to who decided breaks the
seal. The run record gains `first_pass`: the mode, the settings (the key's variable name, never
the key), counts, reasons, total returned cost, latency, and `compared_with_judge` (each pair of
Jev's answer and claim-seal's verdict, counted). A claim-seal `partial` never counts as agreement.

> Note on "agreement" (added when this page moved, 2026-11-09): in the measurement script behind the numbers below, a claim-seal `partial` was mapped to the label says_nothing, so a `partial` agreed with a Jev `says_nothing`. The shipped `compared_with_judge` is stricter: a `partial` never agrees with any Jev answer. So the 11 agreements on the 82 composed claims are the script's count: 4 claim-seal `supported` claims that Jev also called supports, plus 7 `partial` claims that Jev called says_nothing. The shipped counter would give 4. Of the 82, 7 were `supported` and 75 `partial`; Jev was confident on 4 of the 7 and on 29 of the 75 (22 supports, 7 says_nothing), which is the 33. The 25 confident disagreements are the same under either rule.

**Which number is the probability.** The endpoint's `confidence` is not P(choice): it is the
probability rescaled so that an even split is 0 and a certain answer is 1, `(3P - 1) / 2` for these
three answers. So the default threshold 0.80 now means P(choice) 0.80, where an earlier build that
read `confidence` needed P 0.867. When a reply has no usable `probabilities` block, P is taken back
from `confidence` the same way and the answer is marked `probability_basis: "confidence-margin"`
(counted in `first_pass.probability_from_margin`).

**What Jev reads.** The claim and the same window of the captured source that the judge must quote
from. A cited source with no captured body has no window, and its claim is not put to Jev. A source
can try to steer Jev just as it can the judge.

**When Jev fails.** No key, an HTTP error, a timeout, a redirect, a reply that is too large or not
the expected shape: the judge decides that claim (in shadow mode it does anyway), and
`first_pass.fallbacks` counts it by reason. A Jev failure never fails a claim and never marks one
supported.

**Letting Jev decide (not recommended for inferential writing).** `decide` lists the Jev answers
that may decide a claim, from `supports`, `contradicts` and `says_nothing`; the default is none.
A claim is decided by Jev only when every cited source gets an answer at or above the threshold
(default 0.80), the answers do not disagree, and the claim-level answer is in `decide`; then the
judge is not called for it. `supports` becomes `supported`, `contradicts` becomes `unsupported`
with the relation `contradicts`, `says_nothing` becomes `unsupported`; all `says_nothing` gives
`unsupported`, `contradicts` with no `supports` gives `unsupported`, `supports` with no
`contradicts` gives `supported`, and `supports` with `contradicts` goes to the judge. Jev quotes
nothing, so for a claim it calls supported the located passage in the sealed row is the whole
window it read (up to about 2,800 characters), marked `decider.section = "evidence-window"`; the
relation is `undetermined`; and the claim gets no per-sentence spans, so the goes-further check
does not run on it (in `line_states()` every sentence of that item carries the claim's verdict at
card scope).

**Settings.** `JevFirstPass(threshold=0.80, decide=(), model="typesafe/jev-1.14-20261014",
endpoint="https://openrouter.ai/api/alpha/decisions", api_key_env="OPENROUTER_API_KEY",
timeout_s=10, pool_size=4)`. Each request asks the provider for no fallbacks, no data collection
and zero retention. The same settings come from `CLAIM_SEAL_JEV` (on/off),
`CLAIM_SEAL_JEV_THRESHOLD`, `CLAIM_SEAL_JEV_DECIDE` (a comma list, or `none`),
`CLAIM_SEAL_JEV_MODEL`, `CLAIM_SEAL_JEV_ENDPOINT`, `CLAIM_SEAL_JEV_KEY_ENV` and
`CLAIM_SEAL_JEV_TIMEOUT`; on the command line, `--jev`, `--jev-threshold T` and
`--jev-decide supports,contradicts`. The endpoint follows the adapter's rules: https only,
redirects refused, and the key is read when a check starts and never stored or written.

**One request per claim (optional).** By default each cited source is its own request, exactly as
measured below. With `batch=True`, a claim's cited sources go in ONE request: the state is
`{"claim": ..., "sections": [...]}` and the question for source `i` points at `sections[i]` by a
backticked path, the way typesafe's [guide to building with System One](https://docs.typesafe.ai/concepts/how-to-build-with-system-one)
structures a request. The question wording and the three answers are unchanged. The request's cost is shared
equally across its answers in the record. `JevFirstPass(client=...)` hands the calling to your own object
with `ask(state, questions)` returning `{question id: answer}`, where each answer has `.ok`, `.error` and
`.raw` (the endpoint's answer object) and may carry `.cost_usd`, `.latency_s`, `.request_id` and
`.model_returned`: use it to put the calls behind a spend cap, a shared ledger, retries or a cache you
already have. claim-seal imports nothing of that client; it needs no key in the environment, its
failures fall back to the judge like any other, and unless `batch` is also on its requests are the same ones
the default transport would send (one per cited source).

**What was measured.** Two tests, both with `typesafe/jev-1.14-20261014`, each claim asked once.

Both tests applied the 0.80 threshold to the reply's `confidence` field, which is the same as P(choice) 0.867 (see "Which number is the probability" above); the current build applies 0.80 to P(choice), so a rerun would count a few more answers as confident.

*First, 200 human-labelled claim/evidence pairs* (each a short claim and one evidence sentence,
from a public fact-checking dataset). claim-seal's judge had answered the same pairs earlier; its
verdicts were read as supports (`supported`), refutes (relation `contradicts`) or not enough
information (everything else).

| | pairs right | rate |
|---|---|---|
| Jev alone | 164 / 200 | 0.820 |
| claim-seal's judge alone | 160 / 200 | 0.800 |
| Jev first, judge below 0.80 | 171 / 200 | 0.855 |
| Jev first, judge below 0.90 | 169 / 200 | 0.845 |

At 0.80 Jev decided 157 of the 200 pairs (78.5%) and passed 43 to the judge. On those 157 Jev was
right 144 times (0.917); the judge, on the same 157, 133 times (0.847). 13 of Jev's answers at or
above 0.80 were wrong, 7 of them on pairs people labelled "not enough information", which Jev
called supports or contradicts (of the 22 such pairs Jev decided, 15 were right). Cost per pair:
Jev USD 0.0000186, the judge model used in that test USD 0.00512, Jev first at 0.80 USD 0.00121.
Jev's median call took 0.115 s (0.165 s at the 95th percentile), the judge's 3.3 s (6.2 s).

*Then, 140 real claims* that claim-seal had already judged in two briefing pipelines, with no human
labels, so this measures agreement with claim-seal, not accuracy. In one pipeline, short factual
claims from one news page each (58 claims; Jev read the judge's own evidence window), Jev was
confident on 43 and agreed with claim-seal on 40 (0.930). In the other, composed insights that
generalise from their sources (82 claims, 75 of them `partial` to claim-seal; Jev read the judge's
recorded support quotes, because the source text is not stored, which leans any reader towards
"supports"), Jev was confident on 33 and agreed on 11 (0.333). Overall Jev was confident on 76 of
140 and agreed on 51 (0.671). Every one of the 25 confident disagreements was the same: claim-seal
said `partial` and Jev said `supports`. Only 3 of the 140 claims were unsupported or carried a
`contradicts` relation to claim-seal, too few to measure how often Jev would wrongly support
such a claim (it did not on those 3).

What this means: as a replacement for the judge, Jev would turn many `partial` verdicts into
`supported`, so it is not recommended as a first pass for writing with many `partial` claims.
On short factual claims it agreed closely, but the dangerous error is not yet measured. Run it in
shadow mode on your own claims, read `compared_with_judge`, and decide from that.
