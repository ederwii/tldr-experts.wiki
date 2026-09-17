# Release 0.34.0

Nine branches, four merge waves, one release. The headline: the first change in this cycle,
[#332](https://github.com/ederwii/tldr-experts/issues/332), was shipped end-to-end by a
`tldrx run auto` against this repository — not by a person driving the framework, by the
framework driving itself.

## Run auto self-heals

- **A parked `auto` gate now re-checks itself the instant its conditions clear, `--wait-gates`
  or not (see [#342](https://github.com/ederwii/tldr-experts/issues/342)).** Before this, only
  `--wait-gates`'s own poll ever re-measured an `awaiting_gate` stage — answering the blocking
  questions by hand, or letting `run auto` answer them itself, left the gate parked forever
  until someone called `next` again with that flag.
- **The default Build budget gate now parks at a story boundary instead of stopping the stage
  outright (see [#354](https://github.com/ederwii/tldr-experts/issues/354)).** The phase
  ceiling was only checked once, at stage entry, so a stage that could afford its opening
  estimate but ran short mid-flight kept dispatching until the money was gone. It now checks
  the remainder before each new story, lets whatever is already running finish, and parks with
  a named shortfall that `run auto --wait-gates` resumes automatically once the operator raises
  the stage's budget.

## Gates cannot sign lies

One branch, three issues, because they are one failure mode: a gate is only as honest as the
evidence it is allowed to sign.

- **An agent gate can no longer sign evidence dated before the stage it is closing even started
  (see [#144](https://github.com/ederwii/tldr-experts/issues/144)).** A field run found a
  `watch` gate's evidence note timestamped 7 hours before its stage began. The check now
  compares real RFC3339 instants against a new `attempt_started_at` anchor, not a raw string
  compare against the stage's frozen `started_at`.
- **`tldrx reject` now archives the stage's scratch evidence note instead of leaving it for the
  re-run to sign over (see [#199](https://github.com/ederwii/tldr-experts/issues/199)).** A
  rejected attempt's note used to be the first thing the next attempt's signer found — still
  saying `verdict: sign`, about outputs that no longer existed.
- **A revoke no longer strands a later stage `running` with nothing that owns it (see
  [#228](https://github.com/ederwii/tldr-experts/issues/228)).** `reject --stage` marked later
  stages stale but left `status: running` untouched; a later stage with no lock behind it now
  goes back to `ready` alongside going stale, and `run unlock` performs the demotion it used to
  only describe.

## Cost honesty

- **A turn killed mid-flight now banks its cost as absent, not a measured `$0.00` (see
  [#355](https://github.com/ederwii/tldr-experts/issues/355)).** A SIGINT/SIGTERM partial
  result wrote `cost_usd: 0` with no `metered` field, and the tally summed it as a real zero —
  it now writes `cost_usd: null, metered: false`, the same idiom every other unknown-cost turn
  uses.
- **An abandoned Build-story turn now leaves a `run.yml` row, in part (see
  [#337](https://github.com/ederwii/tldr-experts/issues/337)).** The headless orphan case was
  already fixed; this closes the Build-executor half so an abandoned story's cost reaches
  `spent_usd` as an explicit unmetered row instead of vanishing. A live killed-process
  measurement — as opposed to the simulated orphan test this ships with — is what remains open.
- **`budget show`, `run estimate` and the `budget-gate` hook now price a Build stage the same
  way the brake that actually stops `tldrx next` does (see
  [#333](https://github.com/ederwii/tldr-experts/issues/333)).** The three readers defaulted
  `reviewer_share`, `story_cap_multiplier` and `story_cap_floor_usd` instead of reading the
  stage's own values, so a stage that priced its own risk cheaply could show `BLOCKED` while
  the brake would have let the run proceed (or the reverse) — the same shape as #214, on three
  more knobs.

## Boundary reads the recorded branch

- **The boundary gate now diffs the branch Build actually cut, not an epic file's unused
  `branch:` label (see [#225](https://github.com/ederwii/tldr-experts/issues/225)).** Under
  `branch_model: integration`, every epic's stories merge into one recorded branch and the
  epic file's own `branch:` is never cut — a run with eight such epics diffed nothing and
  auto-signed a +31,465/−237-line PR. The condition now reads `run.yml`'s `build.epic_branch`
  and holds, rather than reading `n/a`, when a recorded branch still can't be diffed.
- **The boundary gate now reads a run's stories through the same validated, schema-checked walk
  `ship` uses, instead of its own `03-plan/`-only reader (see
  [#189](https://github.com/ederwii/tldr-experts/issues/189)).** The old reader missed a story
  filed under `04-build/` and silently dropped anything it couldn't parse.

## Generators refused from dod

- **A mutating generator command in a story's `dod` block can no longer run against the
  untouched base tree (see [#362](https://github.com/ederwii/tldr-experts/issues/362)).**
  Measured live: a `.NET` story's `dod` named `dotnet ef migrations add …`, and the base-tree
  probe ran it as a routine measurement — writing a migration into pristine `main` as a side
  effect of asking a question. Generators are now refused both at Plan time and by the
  base-tree probe; `--check`/`--dry-run`/`--diff`/`--verify` forms stay allowed. The dod-gate
  re-run at `status: done` is a known remaining gap, filed as
  [#381](https://github.com/ederwii/tldr-experts/issues/381).

## Merge-wave guards

- **`merge-wave.sh --status` now says `unknown: <reason>` and exits 15 instead of answering
  `idle` when it could not actually look (see
  [#332](https://github.com/ederwii/tldr-experts/issues/332)).** Outside a git repo, or with
  its lock-script sibling missing, it used to report the same "nothing running" a caller would
  see for a genuinely idle repo — a false all-clear that could start a wave over one already
  live.
- **`merge-wave.sh` now diffs a released, dated CHANGELOG section's content, not just its
  heading (see [#336](https://github.com/ederwii/tldr-experts/issues/336)).** A branch written
  before a release and rebased onto main after that release merged cleanly — no conflict, no
  heading touched — and its bullet landed inside the now-dated, supposedly immutable section.
  The gate now refuses with exit 16, naming the section and the first difference. A brand-new
  dated section is still invisible to both CHANGELOG gates — filed as
  [#378](https://github.com/ederwii/tldr-experts/issues/378).

## Test harness TMPDIR guard

- **A spawning test whose `$TMPDIR` sits inside a git work tree can no longer commit scratch
  paths onto the enclosing branch (see [#335](https://github.com/ederwii/tldr-experts/issues/335)).**
  git's own upward repo search walked out of the fixture sandbox and found the worktree's repo;
  one `bun test` preload now refuses at startup, named, when the resolved `$TMPDIR` is inside a
  work tree, covering roughly 85 spawning fixtures without touching any of them.

## One derivation

- **`round2` and the exit-code table are each defined in exactly one place now (see
  [#174](https://github.com/ederwii/tldr-experts/issues/174)).** Nine files carried their own
  copy of `round2`; the exit-code table was restated three times under different names. Both
  collapse to their canonical export, with a shape test refusing the next copy — the same
  precedent `test/pack-templates.test.ts` already set for overlay ids.

## The first self-hosted run

[#332](https://github.com/ederwii/tldr-experts/issues/332) — the `--status` false-all-clear fix
above — was produced end-to-end by a `tldrx run new … --scope bugfix --ship pr` run against
this repository (run `260917-status-idle-false-clear`, tldrx 0.33.0), landing as
[PR #374](https://github.com/ederwii/tldr-experts/pull/374). Figures below are cited from the
[#332 close comment](https://github.com/ederwii/tldr-experts/issues/332), which sourced them
from that run's `run.yml` and `events.jsonl`:

- **Cost:** $3.57 total, against a pre-run prediction of $8.30 — actual was 43.0% of predicted.
- **Wall time:** 11m46s, against a pre-run prediction of 45 minutes — actual was 26.1% of
  predicted.
- **Human interventions:** 0 by the gate mechanism. Four `gate.requested` events, all resolved
  by matching `gate.approved` events with `held_by: []`; zero `gate.parked` events.
- **Pre-merge review found 2 defects before `main`:** an exit-code collision with `release.sh`'s
  own reserved 14 (moved to 15), and a CHANGELOG bullet the story's `touches` allowlist had
  excluded even though the plan asked for it — the plan/allowlist inconsistency that let that
  through is now its own issue,
  [#376](https://github.com/ederwii/tldr-experts/issues/376).

The one CI red on that merge's own commit (`test/merge-wave.test.ts`'s interrupted-merge exit
code) was diagnosed as the same still-open #237 flake, not a defect of this merge — see
AGENTS.md §4.

## Pre-merge review, this cycle

As reported by the driver session: across the nine branches that shipped 0.34.0, pre-merge
review sent five back with a real defect before `main` — 7 defects total:

- PR #374 (#332): 2 — the exit-14/exit-15 collision, the excluded CHANGELOG bullet.
- The #144/#199/#228 branch: 3 — the attempt-anchor comparison, the RFC3339-vs-string compare,
  and the archive-collision naming.
- The #362 branch: 1 — the `--check` verify-flag exemption.
- The #333/#174 branch: 1, cosmetic — a follow-up comment fix.

## Follow-ups opened this cycle

- [#375](https://github.com/ederwii/tldr-experts/issues/375) — A headless turn that exits 1
  while its result document says subtype success is classified as a stage failure even though
  every declared output is on disk — attempt 2 then settles it at $0.
- [#376](https://github.com/ederwii/tldr-experts/issues/376) — The plan can ask a story to edit
  a file its own touches allowlist forbids — CHANGELOG.md was named in a step and excluded from
  touches, so the developer correctly skipped the bullet AGENTS.md §5 requires.
- [#377](https://github.com/ederwii/tldr-experts/issues/377) — The four SIGTERM/interrupted-merge
  tests in test/merge-wave.test.ts assert a bare exit code, so even #373's kept-sandbox artifact
  could not explain the next occurrence (see #237).
- [#378](https://github.com/ederwii/tldr-experts/issues/378) — A branch that introduces a
  brand-new dated `## X.Y.Z — YYYY-MM-DD` CHANGELOG section is invisible to both of
  merge-wave.sh's CHANGELOG gates (see #336).
- [#379](https://github.com/ederwii/tldr-experts/issues/379) — #228's "nothing holding it" check
  never looks at `.lock` / a live pid.
- [#380](https://github.com/ederwii/tldr-experts/issues/380) — merge-wave.sh's #336 guard prints
  'printf: write error: Broken pipe' once per dated CHANGELOG section (45x per wave) — awk exits
  early on a pipe.
- [#381](https://github.com/ederwii/tldr-experts/issues/381) — The #362 generator guard covers
  plan validation and the base-tree probe, but not dod-gate's own re-run at status: done; the
  classifier is a by-name heuristic with named blind spots.
- [#382](https://github.com/ederwii/tldr-experts/issues/382) — permissionRefusal's structural
  non_execution_kind check is measured on one provider/version and two refusal sentences —
  coverage on other hosts is unmeasured (residual of #267).
