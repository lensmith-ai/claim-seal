# How claim-seal was built, and what has been checked

The short version is in the [README](../README.md#how-this-was-built).

## Who did what

- **Me (Arya):** I designed claim-seal and I decide what it does. As of 2026-10-26 it runs on every brief my briefing tool writes. I click through to the cited sources by hand, to see that what a claim says is really in the source, and that when a claim goes further, the going further is real. Everything I have checked this way has held up.
- **My agent team:** Sal, which runs on Hermes, and my agent command center, which uses several models, including Claude and OpenAI's Codex and GPT models. They wrote the code, the tests and the first draft of this documentation.
- **What I did not do:** I have not read every line of the code. The checks below stand in for that.

## What has been checked

| Check | What it covers | Result |
|---|---|---|
| Automated tests | the whole library, the CLI, the demo, the security fixes | 379 tests pass (`python3 -m unittest discover -s tests -t tests`) |
| AI security review | five high and four medium problems found before the first public release | all fixed, each with a test that failed before the fix ([details](security-review.md#what-changed-after-the-security-review)) |
| Private-string scan | `tools/scan_private.py`: server paths, key and token shapes, id shapes, in files and in history | runs in `sh tools/ci.sh` |
| Build check | `tools/build_check.sh`: build the wheel, install it clean, run the demo | runs in CI |
| CodeQL | `.github/workflows/codeql.yml` | runs on every push |

## What has not been checked

- The [Jev first pass](jev-first-pass.md) is new and off unless you turn it on. When it is on, it only records Jev's answers beside the judge's unless you also let it decide. Its numbers come from two measurements (200 human-labelled pairs, and 140 real claims compared with claim-seal's own verdicts), not from my own checks of real briefs. On the real claims, every one of the 25 confident disagreements was claim-seal saying partial and Jev saying the source supports it.
- The steps that are repository settings or signatures (private vulnerability reporting, secret scanning, signed tags, attestations) are listed with their receipts in [RELEASING.md](../RELEASING.md). None of them is claimed as done by the code.
- No human has audited the code.

Treat claim-seal as a working experiment. If something is off, open an issue ([how](../CONTRIBUTING.md)).
