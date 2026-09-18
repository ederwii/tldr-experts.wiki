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

1. **Human interventions per run** — latest measured run: **0**, on
   [#332](https://github.com/ederwii/tldr-experts/issues/332)'s own run
   ([PR #374](https://github.com/ederwii/tldr-experts/pull/374)), by the gate mechanism (4
   `gate.requested` events, 4 matching `gate.approved`, 0 `gate.parked`). Target: 0. This is
   one data point, not yet a trend — the two larger runs before it (2026-09-15, 2026-09-16)
   still measured 0 and 9 respectively.
2. **Predicted vs. actual cost and time** — first prediction made and audited on that same run:
   predicted $8.30 / 45 min, actual **$3.57 (43.0% of predicted) / 11m46s (26.1% of
   predicted)**. Target: within ±30%; this run landed outside that band by overestimating, not
   underestimating — see [Release 0.34.0](Release-0.34.0) for the full figures, cited from the
   [#332 close comment](https://github.com/ederwii/tldr-experts/issues/332).
3. **Defects caught by the independent reviewer before merge, vs. found after** — 0.34.0 cycle
   (as reported by the driver session): **7 defects caught before merge, 0 found after**, across
   5 of the cycle's 9 branches. The `ci` reds seen on some of those merges were the still-open
   #237 interrupted-merge flake (AGENTS.md §4), not defects introduced by the merges themselves.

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

**0.34.0** carries four merge waves' worth of follow-up: run auto self-heals a parked gate and
a budget-starved Build stage instead of stopping cold
([#342](https://github.com/ederwii/tldr-experts/issues/342),
[#354](https://github.com/ederwii/tldr-experts/issues/354)); gates can no longer sign evidence
that predates the attempt, or sign over a rejected attempt's stale note
([#144](https://github.com/ederwii/tldr-experts/issues/144),
[#199](https://github.com/ederwii/tldr-experts/issues/199),
[#228](https://github.com/ederwii/tldr-experts/issues/228)); an interrupted or orphaned turn
banks its cost as absent, never a measured zero
([#355](https://github.com/ederwii/tldr-experts/issues/355),
[#337](https://github.com/ederwii/tldr-experts/issues/337) in part), and the budget readers
price a stage the same way the brake does
([#333](https://github.com/ederwii/tldr-experts/issues/333)); the boundary gate diffs the
branch Build actually recorded, not an unused label
([#225](https://github.com/ederwii/tldr-experts/issues/225),
[#189](https://github.com/ederwii/tldr-experts/issues/189)); a `dod` block can no longer run a
mutating generator against the base tree
([#362](https://github.com/ederwii/tldr-experts/issues/362)); `merge-wave.sh` gets two new
guards, a real `--status` failure signal and a dated-CHANGELOG content diff
([#332](https://github.com/ederwii/tldr-experts/issues/332),
[#336](https://github.com/ederwii/tldr-experts/issues/336)); the test harness refuses a
`$TMPDIR` inside a git work tree ([#335](https://github.com/ederwii/tldr-experts/issues/335));
and `round2` plus the exit-code table are each down to one definition
([#174](https://github.com/ederwii/tldr-experts/issues/174)). Full write-up, the first
self-hosted-run milestone and the per-branch review tally: [Release 0.34.0](Release-0.34.0).
**Released 2026-09-17 as v0.34.0** — release commit `ee36e4e`, tag pushed at 13:33Z; npm publish runs from the tag (see [Release-0.34.0](Release-0.34.0)).

**0.35.0** is wave 5 itself, released the same day: gate approvals close the fix-list findings they name, facts keep an alias across an id change, and no tracked file names a private workspace any more — nine issues, 12 defects caught before `main`, 0 after, one branch held for four review rounds. Full tally: [Release 0.35.0](Release-0.35.0).
**Released 2026-09-18 as v0.35.0** — release commit `45aa25c`, tag pushed at 00:02Z; npm `latest` = 0.35.0 (see [Release-0.35.0](Release-0.35.0)).

**0.36.0** is wave six, the P1 cost and autonomy backlog, released the same evening: facts.yml stops riding whole into every prompt (a one-line index, a named Build ceiling, dedupe), a headless turn whose exit code disagrees with its own success settles instead of relaunching, and three more savings land before a paid turn is spent. 5 defects caught before `main`, 0 after: [Release 0.36.0](Release-0.36.0).
**Released 2026-09-18 as v0.36.0** — release commit `aa09da2`, tag pushed at 17:52Z; npm `latest` = 0.36.0 (see [Release-0.36.0](Release-0.36.0)).

Next: the leaf commands the consumer-side driver asked for (#385 #386 #387 #388), #238 if the owner wants it, and the next clean autonomous run to extend the predicted-vs-actual trend beyond its first data point.

## What we are doing now

0.36.0 is out. Waiting for the owner to pick the repo and seed of the next measured autonomous run; #341 and #337 wait for that run's captures.
