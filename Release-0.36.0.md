# Release 0.36.0

Wave six — the P1 cost and autonomy backlog: four branches, ten issues closed, one release,
every branch read by an independent reviewer before it reached `main`. The number this time:
**5 defects caught before merge, 0 found after**, on 4 of 4 branches — and every one of the
five was the kind that would have accepted wrong work or refused right work in the field.

Release commit `aa09da2`, tag `v0.36.0` pushed 2026-09-18 at 17:52Z; npm `latest` = 0.36.0
(registry measured 18:06Z); publish run 35376843551 (15/15 steps), ci 35376840960
(13 + 1 skipped), docs 35376841023 (14/14). Global install on the maintainer's box: 0.36.0.

## What shipped

- **`facts.yml` stops riding whole into every prompt** (#216, merge `792a339`). The what and
  how stages now get a one-line-per-fact index and the rule "read the file for the full text";
  Build's `### Facts already on record` sits under a named byte ceiling that cuts on whole
  facts; the ledger dedupes twins on normalised text at append (both writers inherit it) and
  `tldrx facts dedupe [--dry-run]` retires the twins already there as a `superseded_by` chain;
  the facts share is its own line in the context ledger. Measured by the implementer on a
  120-fact fixture ledger: the what bundle's facts section went from 48,150 B to 17,490 B. The
  design choice (index vs. an area filter) was applied as the question's default on timeout,
  not as an owner decision — recorded as such on the issue.
- **A dead turn is told apart from a failed one** (#375, #357, part of #341; merge `dc3091b`).
  A headless turn whose exit code is non-zero while its own result says `subtype: success`,
  with every declared output on disk, settles as done and records the disagreement additively
  (`exit_disagreement`) instead of buying a relaunch — the case that cost one of five relaunches
  in the field. Build story rows finally carry `failure_kind` (the plumbing existed; three push
  sites never copied it). A rate-limit death is classified from its raw text, word-bounded, when
  no stream frame attested it; #341 stays open until a real capture lands.
- **Three more savings before a paid turn** (#351, #352, #353, closing #345; merge `3a1b558`).
  Watch's kept-card pre-pass gets the same visible `[src:]` repair as its validation loop; an
  over-cap acceptance item is split mechanically at a sentence boundary outside its citation and
  only kept when every piece re-validates; a retry whose prior attempt died by the wall
  (timeout, kill, rate limit) with complete, valid, checks-passing outputs settles at $0 —
  never when the agent itself reported the failure.
- **Three small fixes** (#383, #380, #376; merge `a1fe2dc`). An empty facts ledger round-trips
  as `facts: []`; merge-wave's CHANGELOG section reader consumes its pipe instead of spraying
  `Broken pipe` once per dated section (0 on the first wave that ran it, against 47–48 before);
  the plan gate refuses a story whose step edits a path outside its `touches`, covering
  directory entries the way every other touches check does.

## Review tally — defects caught before `main`

- #375 branch: 1 — the rate-limit text regex had no word boundaries; "corporate limit" would
  have classified a turn as a rate-limit death.
- #216: 1 — two `### Changed` groups under one unreleased heading after the rebase.
- #345 family: 1 Important — the settle-from-disk ignored the prior attempt's `failure_kind`;
  an attempt the agent itself reported as failed, with structurally valid files, would have
  been settled as done at $0 (confirmed by the reviewer's probe). Plus one test-coverage
  regression (the checks-guard test short-circuited by the new guard), fixed before merge.
- Fillers: 1 — the touches gate compared paths by exact equality while every other touches
  check covers a directory's subtree.

CI: one still-undiagnosed flake, #237, hit 2 of the 4 merges (both green on a same-sha
re-run); both hits are recorded on #237 as data points, not explanations.

## Follow-ups opened this cycle

- [#390](https://github.com/ederwii/tldr-experts/issues/390) — Build's `spawnDeveloper` has
  the same exit/subtype disagreement #375 fixed elsewhere, but no declared-outputs list to
  settle against.
- [#341](https://github.com/ederwii/tldr-experts/issues/341) and
  [#337](https://github.com/ederwii/tldr-experts/issues/337) stay open for a live capture: a
  turn that died on the provider's quota, and a Build process really killed mid-turn.
