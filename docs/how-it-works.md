# How claim-seal works

The long version. The short version is in the [README](../README.md).

**claim-seal checks whether each claim in a piece of writing is actually backed by the sources it cites, sentence by sentence, and seals the result so a later edit shows.**

**How it judges meaning.** A language model reads each cited sentence next to the source passage it cites and decides what the sentence does with the source: says the same thing, goes further than it, contradicts it, or can't tell. It does not search the writing for particular verbs. The short list of relation words below is only the fixed set of labels the model must answer with (a fixed set keeps results comparable from run to run); a near word in the model's answer, such as "conflicts" or "disputes", is read as its label. A sentence that cites a source but has nothing to do with it does not pass: the supporting quote must be found word for word in that source, or the claim is not supported (finding it proves the passage is in the source; whether the passage backs the claim is still the model's reading, see [What it does not do](../README.md#what-it-does-not-do)). It only checks writing against the sources that writing cites; it cannot check a sentence against a source it was never given. One separate check is word-based and says so: the overclaim heuristic (see [Attribution overclaim](#attribution-overclaim-a-heuristic)) reads the verb the writing itself uses about its source ("the report says") and only adds a warning.

Check each claim in a piece of writing against the sources it cites. Record, sentence by
sentence, whether the writing says what a source says, goes further than it, or contradicts it
(the "goes further" check). Seal the claim-evidence rows (per claim and citation: the outcome, where each
supporting passage sits in the source (offsets and SHA-256 digests, never the text), the relation verb, whether the judge chose that verb, and the source binding)
in a SHA-256 digest chain, so a later edit to those rows shows. The seal does NOT cover the claim
verdicts and their reasons, the per-sentence relations and goes-further labels, or the record's
rule-id summary: see [what the seal covers](#the-seal-and-its-limits).

## The two passes

**Pass 1, resolution (pure code, free).** Does each cited reference exist in the sources? Titles
are matched exactly (ignoring case and spacing) or fuzzily (token overlap of at least 0.6). A
fabricated citation, naming something that was never in the material, comes out
`unresolved`. An unresolved citation is never sent to pass 2: asking a model whether a source
nobody can find supports a claim would produce a confident answer about nothing.

**Pass 2, support (one model call per claim).** For claims with at least one resolved citation,
the judge reads the cited text and returns:

| field | meaning |
|---|---|
| `verdict` | `supported` (states or directly implies the claim), `partial` (related and consistent, but does not carry it all), `unsupported` |
| `why` | one sentence naming the deciding detail |
| `citation_spans` | for each citation, the phrase of OUR writing it bears on (`span_quote`) and how that sentence relates to it (`span_relation`) |
| `relation`, `strength` | the claim-level relation verb and a 0-100 grade (judgements, not evidence) |
| `evidence_spans` | the passage of the SOURCE that carries the claim (`support_span`) |
| `citation_bears` | one own-words sentence per source on how it bears on the claim |

Then everything the model said is checked by code, fail-closed:

- A span quote is kept only if it occurs **exactly once in exactly one field** of the
  writing: the claim, its why-it-matters, or one detail (a field may hold several sentences).
  Case, whitespace and smart punctuation are forgiven; paraphrase is not. The stored quote is
  sliced from our text, never copied from the model's. Every span records its producer.
- A span that lands on the thesis may move to the supporting sentence the source overlaps most
  (at least 3 shared content words and a quarter of the sentence, no ties). A moved span drops
  the judge's relation, because the judge never rated that sentence.
- An evidence passage must be found in the captured, digest-pinned source document. An
  ambiguous quote may grow by up to 1,536 characters of context to become unique; otherwise it
  is refused rather than guessed.
- A `supported` verdict with no located passage is recorded as `unresolved`, not supported,
  everywhere a result is read: the evidence row, the claim's verdict in the annotated brief, the
  verdict counts, the overall status and `line_states()`. A claim is reported `supported` only when
  its sealed evidence rows include one for that claim (same position, same claim-text digest) that
  is `supported`, with `evidence: present` and located spans carrying their offsets and the
  source document's digest. Otherwise the claim's verification carries
  `verdict_override: {"rule": "support-not-located", "judge_verdict": "supported"}` and its `why`
  begins "recorded unresolved: the judge said supported". One located citation is enough to carry
  a claim with several. A `partial` is never recorded as `unsupported`, unless the judge also
  named the relation `contradicts` (see below). A missing or unreadable verdict is `unchecked` or
  `unknown`, never a pass.

Claim verdicts: `supported`, `partial`, `unsupported`, `unresolved` (pass 1 found nothing),
`unchecked` (no usable verdict). The brief's overall status is one of `ok`, `unsupported`,
`unresolved`, `partly-checked` (some claims checked, some not), `verifier-error`.

## Relations and the goes-further check

| relation | meaning | goes further? | what a reader-facing page prints for that sentence |
|---|---|---|---|
| `says` | the source itself states it | says it | no line state of its own: the sentence carries its claim's verdict; "supported" at line level only if a separate sentence-level check said so |
| `implies` `suggests` `connotes` `follows` `explains` `posits` `illustrates` | the writing takes a step beyond the source; the verb names the step | goes further | "goes further" (only when that citation resolved; otherwise the sentence is left out) |
| `contradicts` | the source disagrees | contradicts | left out, never printed; on the claim sentence itself the whole item is omitted |
| `undetermined` | the judge did not rate it | unrated | no line state of its own |
| any other word from the judge | can't tell | unrated | "can't tell" at line level; never the claim's verdict, never supported |

### Relation words

**These words are the model's answer labels, not words searched for in the writing.** The model reads each sentence beside its source and judges the meaning (see [How it judges meaning](#how-claim-seal-works) at the top). The writing can say "conflicts", "disputes" or use no verb at all; that does not change the result. The lists below only matter when the model answers with a near word instead of a label.

The judge is offered exactly the ten words above. When it answers with a near word anyway, one
function, `read_relation`, reads it: trimmed, lower-cased, then sorted into an existing class by
the one list in `claim_seal/relations.py` (`RELATION_SYNONYMS`):

| the judge wrote | read as |
|---|---|
| states, stated, reports, reported, notes, noted, describes, described, writes, wrote, announces, announced, confirms, confirmed, said | `says` |
| implied, infers, inferred, argues, argued | `implies` |
| suggested, connoted, followed, explained, posited, illustrated | the matching step-beyond verb |
| contradicted, refutes, refuted, denies, denied, disputes, disputed, disagrees, disagreed, conflicts, rejects, rejected | `contradicts` |
| **anything else** | **`undetermined`, marked unknown** |

**For a sentence, an unknown word is can't tell, never supported.** A sentence span keeps the
judge's word and how it was read (`sentence_relation_raw`, `sentence_relation_read`: `synonym` or
`unknown`). A sentence read from an unknown word shows as "can't tell" in `line_states()`: it
never takes its claim's verdict and never prints as supported. (The judge's own `undetermined`
keeps the published rule above: no line state of its own.)

**For a claim, an unknown word is recorded, and the verdict word decides.** The claim-level
relation is a judgement beside the verdict, not the verdict. An unknown word there is read as
`undetermined` and kept on the evidence row (`relation: undetermined`, `relation_raw`,
`relation_read: unknown`, all sealed); the claim's verdict is the judge's verdict word, and an
evidence row is `supported` only when that word is `supported` and its passage was located. So a
judge that answers `supported` with a word the list does not know (`supported` + `pondered`)
leaves a supported claim, and its sentences print by the sentence rules above. Only `contradicts`
and its synonyms change a claim verdict (below). We chose to record rather than override here:
an unknown word is not evidence of disagreement.

The claim guard, the evidence pass, the per-sentence intake and the page views all use this
reader, so they cannot disagree. A relation word handed straight to `line_states()`,
`goes_further()` or `line_rule()` in a hand-built brief that is neither a vocabulary word nor a
synonym is refused with `UnknownRelation`, because nothing says where it came from.

### Contradicts wins

**A judge that names `contradicts` (or a synonym of it) has said the source disagrees, and that
wins over its verdict word.** When the claim-level answer is `supported` or `partial` with the
relation `contradicts`:

- the claim verdict is recorded **`unsupported`**; the verification block carries
  `verdict_override: {"rule": "relation-contradicts", "judge_verdict": "supported" | "partial"}`
  and its `why` begins "recorded unsupported: the judge named the relation contradicts";
- its evidence rows are `unsupported` with the rule id `EVIDENCE-RELATION-CONTRADICTS`, and keep
  the relation `contradicts` (sealed like every other row);
- no line of it prints: an `unsupported` claim is omitted from `line_states()`.

An `unsupported` verdict with `contradicts` stays as the judge gave it (rule
`EVIDENCE-MODEL-UNSUPPORTED`). Separately, a sentence whose own relation is `contradicts` is left
out whatever its claim's verdict. So `contradicts` never comes out supported or partly supported:
not as a printed line, not in the sealed record, not as a claim verdict. Because every guard uses
the same reader, `"contradicts "`, `"Contradicts"` and every synonym in the table count.

With the evidence pass on (the default) the prompt asks the judge for the claim-level relation.
With it off (`evidence=False`, `--no-evidence`) no passage is located, so **no claim can come out
`supported`**: a judge's `supported` is recorded `unresolved` (rule `support-not-located`). Also with
it off, the prompt does not ask for the claim-level relation, so the override fires
only when a judge volunteers the relation anyway; the library keeps that relation on both paths
so a volunteered `contradicts` is never ignored. Sentence-level relations are asked for whenever
spans are on.

This rule was measured, not assumed: in an internal, preregistered agreement test on public
refutation items (not yet published), 6 of 80 came back `partial` + `contradicts`. An earlier
version recorded such claims as `unchecked`, which hid real refutations.

### Attribution overclaim (a heuristic)

**This is the one check that matches words in the writing itself, and it is narrow on purpose.** It only raises a flag for a person to reread; it never changes a verdict or what a page prints. A model could do this job better; that is not built.

A second, pure-code check reads the attribution verb the WRITING uses about its source and
compares it with the judge's relation for that sentence. It runs only on item sentences that
carry a validated per-sentence span (the claim, its why-it-matters or a detail); analysis
statements, the connection, and sentences no span landed on are not checked.

| the writing's verb | the sentence's relation | flag and message |
|---|---|---|
| strong: says, said, states, stated, reports, reported, describes, described, writes, wrote, notes, noted, announces, announced, confirms, confirmed, shows, showed, found, finds | a step beyond (implies, suggests, ...) | `overclaim`: "possible overclaim: the writing says the source states it, but the source only implies it ..." |
| strong | contradicts | `misattribution`: "possible misattribution: ..." |
| hedged: argues, argued, claims, claimed, suggests, suggested, believes, believed, predicts, predicted, proposes, proposed, expects, expected, thinks, thought, speculates, speculated | says | `understated` (informational, not a problem) |
| anything else, no verb, or an undetermined relation | | no flag |

**Treat a flag as a prompt to reread the sentence, not as a finding.** It is English only and
a heuristic. The verb is a whole-word, case-insensitive match; when the sentence names the cited
source, the first listed verb after that name counts, otherwise the first in the sentence. These
cases are handled in code (each has a test):

- a listed word right after "the", "its", "these" and similar is a noun ("the reports");
- a listed word that opens the sentence is a plural-noun subject ("Reports show ...");
- the compounds "United States", "Member states", "TV shows", and hyphenated words
  ("Lost-and-found"), are skipped;
- a listed word inside the cited source's own name is skipped ("Council Notes");
- a listed word inside quotation marks is quoted speech, not the writing's attribution;
- a negation among the three words before the verb skips it ("never said", "has not
  confirmed"); the negations are not, never, no, didn't, hasn't, doesn't, don't, isn't, wasn't,
  won't;
- a sentence ending in "?" is not checked.

Known misfires that remain:

- a verb about someone other than the source ("The mayor says ..."), including one placed
  after the source's name ("Harbour Press, which the mayor says is biased, noted ...");
- a plural noun after an adjective or another noun ("Recent reports show", "Police notes");
- the passive "It was found that ...";
- a negation further away ("Nothing in Harbour Press states ...");
- hedges not on the list ("estimates", "warns", "insists").

Each result is `{attribution_verb, attribution_strength, relation, flag, message}`. Results
appear in `judge()`'s `result["attribution"]`, on every line of `line_states()`, and in the CLI
report. **It never changes a verdict or what a page prints, and it is not part of the seal.**

## The seal and its limits

`judge()` returns a claim-evidence record: one outcome row per claim per citation, holding only
identities (offsets, SHA-256 digests, counts, verbs), never source text. The record is sealed:

```
chain_0 = sha256(canonical({"contract": "claim-evidence/v1", "outcome_count": N}))
chain_k = sha256(chain_{k-1} + canonical({"outcome": row_k, "stage_a_binding": binding_k}))
```

**What it covers:** the rows in `claim_evidence.outcomes`, each hashed whole: the claim it
belongs to (by a digest of the claim text, recorded in the row but NOT re-checked against the
brief by `verify_seal()`, so editing a claim's text in the brief still verifies), the citation,
the support state and its reason, every evidence span, the relation verb, `relation_source`
(whether the judge chose the verb or it was defaulted), strength, corroboration and the source
binding. With the optional [Jev first pass](jev-first-pass.md) on, each row also holds a
`decider` block (who decided the claim, the mode, and Jev's answers), so changing who decided
breaks the chain too. Editing a row, upgrading a verb, appending, deleting or reordering rows, or relabelling
a defaulted verb as the judge's own all break the chain, and `verify_seal()` returns False.

**What it does not cover:** everything else in a `judge()` result. That includes the claim
verdicts and their `why` in `result["brief"]`, the per-sentence spans with their relations and
goes-further labels, the line states a page derives from them, the attribution-overclaim results
(`result["attribution"]`), the run record in `result["verification"]`, and the record's own
`verification.rule_ids` and `capture_time_result`. Changing any of those leaves `verify_seal()`
True. Keep the whole result under version history if you need those fields witnessed too.

**The limit, plainly:** the chain has no key. Anyone who can rewrite a row can recompute the
chain and write the new value beside it, and `verify_seal()` will then pass (a test pins this).
The seal is tamper-evident only alongside version history: commit the record, or publish its
seal value somewhere you do not control alone, and a later rewrite shows up as a change to a
value that was already witnessed. It is not authentication and says nothing about who wrote the
record. Sources are pinned the same way: their SHA-256 digests (raw, and after the `norm/v1`
normalizer) are taken when you hand them to `judge()`, and a source that drifts after an earlier
capture is refused. `normalizer_sha256` is the digest of this library's own normalizer source
file (`claim_seal/normalize.py`), so it differs from the digest the original composer records
for `norm/v1`, although the transformation is the same.
