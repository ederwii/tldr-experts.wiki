# tldr-experts

Welcome to the tldr-experts wiki!

**tldr-experts** is an evidence-first, file-based AI development framework: five stages —
**what · how · plan · build · watch** — with a gate on every one, and every claim cited or
refused. The workflow and the persisted state format are provider-independent; the automated
runner currently supports Claude Code and Codex. It can run unattended with `tldrx run auto`.

- Repo: https://github.com/ederwii/tldr-experts
- [README](https://github.com/ederwii/tldr-experts#readme)
- [CHANGELOG](https://github.com/ederwii/tldr-experts/blob/main/CHANGELOG.md)
- [Roadmap](https://github.com/ederwii/tldr-experts/blob/main/docs/ROADMAP.md)

## North star

**A feature described in a GitHub issue ships as a merged pull request with no human
intervention, with cost and time predicted before the run and audited after it.**

Three metrics we track on every run, on the way to that:

1. **Human interventions per run** — latest measured run: 9. Target: 0.
2. **Predicted vs. actual cost and time** — not predicted yet. Target: within ±30%.
3. **Defects caught by the independent reviewer before merge, vs. found after** — as of
   2026-09-16, 2 of 4 branches came back from review with a real fix needed before merge.

## Where we are (2026-09-17)

Two unattended runs have shipped a feature all the way from a seed to a merged pull request,
with no code written by hand in between:

- A 2-story run on 2026-09-15: **$22.91, 53 minutes.**
- A 5-story run on 2026-09-16: **$40.61, 6h55m, 9 operator interventions** — every one traced
  to a framework defect, none a design flaw in the approach.

Ten efficiency adjustments released this week cut pre-build spend from **$12.77 to $3.44
(−73%)**.

**0.32.0 (2026-09-16)** shipped the seven fixes those nine interventions pointed at:
[#359](https://github.com/ederwii/tldr-experts/issues/359),
[#360](https://github.com/ederwii/tldr-experts/issues/360),
[#361](https://github.com/ederwii/tldr-experts/issues/361),
[#364](https://github.com/ederwii/tldr-experts/issues/364),
[#365](https://github.com/ederwii/tldr-experts/issues/365),
[#366](https://github.com/ederwii/tldr-experts/issues/366),
[#367](https://github.com/ederwii/tldr-experts/issues/367), with
[#363](https://github.com/ederwii/tldr-experts/issues/363) shipped in two parts.

**0.33.0 (2026-09-17)** shipped the six follow-ups that cycle surfaced — the remainder of #363
as [#371](https://github.com/ederwii/tldr-experts/issues/371), and
[#368](https://github.com/ederwii/tldr-experts/issues/368),
[#369](https://github.com/ederwii/tldr-experts/issues/369),
[#370](https://github.com/ederwii/tldr-experts/issues/370),
[#372](https://github.com/ederwii/tldr-experts/issues/372),
[#373](https://github.com/ederwii/tldr-experts/issues/373). Every branch in both releases was
read by an independent reviewer before it merged; across the 13 branches, review sent 6 back
with a real defect that would otherwise have reached `main`.

Next: a clean autonomous run measured against the three metrics above, then a write-up with
the real numbers.

## What we are doing now

Choosing the issue for the clean autonomous run, and predicting its cost and time before it
starts so the prediction can be audited after.
