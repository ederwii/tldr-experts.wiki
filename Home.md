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

## Where we are (2026-09-16)

Two unattended runs have shipped a feature all the way from a seed to a merged pull request,
with no code written by hand in between:

- A 2-story run on 2026-09-15: **$22.91, 53 minutes.**
- A 5-story run on 2026-09-16: **$40.61, 6h55m, 9 operator interventions** — every one traced
  to a framework defect, now filed as an issue, none a design flaw in the approach.

Ten efficiency adjustments released this week cut pre-build spend from **$12.77 to $3.44
(−73%)**.

The current unreleased work is **reliability of unattended runs**. Tracking issues:
[#359](https://github.com/ederwii/tldr-experts/issues/359) (shipped),
[#360](https://github.com/ederwii/tldr-experts/issues/360) (shipped),
[#361](https://github.com/ederwii/tldr-experts/issues/361) (shipped),
[#363](https://github.com/ederwii/tldr-experts/issues/363),
[#364](https://github.com/ederwii/tldr-experts/issues/364),
[#365](https://github.com/ederwii/tldr-experts/issues/365),
[#366](https://github.com/ederwii/tldr-experts/issues/366),
[#367](https://github.com/ederwii/tldr-experts/issues/367).

Next: a clean autonomous re-run measured against the three metrics above, then a write-up with
the real numbers.

## What we are doing now

Shipping the reliability fixes above in reviewed merge waves, then running the clean
autonomous re-run.
