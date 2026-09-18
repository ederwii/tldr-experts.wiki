# Release 0.35.0

Wave five of the audited backlog: nine branches, one release, every branch read by an
independent reviewer before it reached `main`. The headline this time is not a feature but a
number: **12 defects caught before merge, 0 found after**, across 7 of the 9 branches — and one
of those branches needed four review rounds before it was allowed in.

Release commit `45aa25c`, tag `v0.35.0` pushed 2026-09-17 at 00:02Z (UTC 2026-09-18); npm
`latest` = 0.35.0 (registry measured 00:18Z); publish run 35289429261 (15/15 steps), ci
35289427168 (13 + 1 skipped), docs 35289427192 (14/14).

## What shipped

- **A human gate approval whose note names the fixing commit closes that fix-list finding
  ([#344](https://github.com/ederwii/tldr-experts/issues/344)).** The sha must be reachable
  from the finding's own story branch, or the note must name the story; an unreachable named
  sha is recorded as `claimed-unverified`, a sha that matches no story lands on the gate's own
  record, and findings the note is not about stay byte-identical. The verifier moved out of the
  Build orchestrator into a data-only leaf.
- **A fact keeps a `was_id` alias across an id change
  ([#338](https://github.com/ederwii/tldr-experts/issues/338)).** Citations under the old id
  still resolve; an alias that collides with a live id is refused naming both.
- **`validateWorkspace` enforces the single-argv rule the DoD gate already applied
  ([#181](https://github.com/ederwii/tldr-experts/issues/181))** — quote-aware, so a documented
  `sh -c "…|…"` is not refused, and reported once, not twice.
- **`tldrx story reopen` refuses a finished or Build-approved run
  ([#227](https://github.com/ederwii/tldr-experts/issues/227))** and names the way back.
- **A damaged `budget.yml` reads as absent-with-reason
  ([#245](https://github.com/ederwii/tldr-experts/issues/245))** instead of resurrecting the
  frozen ceiling from `run.yml`; the dashboard says so.
- **The fix list's on-disk door is documented as the human escape hatch it already was
  ([#269](https://github.com/ederwii/tldr-experts/issues/269)).**
- **The phase-id shape guard catches a second derivation in any order
  ([#204](https://github.com/ederwii/tldr-experts/issues/204)).**
- **No tracked file names a private workspace any more
  ([#191](https://github.com/ederwii/tldr-experts/issues/191),
  [#389](https://github.com/ederwii/tldr-experts/issues/389)).** The two fixture families that
  carried real workspace data are invented content of the same shape; the fixture whose file
  name carried a name is renamed; evidence citations in src, docs and tests keep their dates
  and figures under neutral labels (W1–W3); and the guard is a blanket ban over content and
  tracked paths in every spelling of the names, with a control so the ordinary Spanish verb one
  of them coincides with is never flagged.

## Review tally — defects caught before `main`

- #204: 1 — the branch overwrote the released `## 0.34.0` heading.
- #181: 2 — a quote-blind check refused a documented `sh -c "…|…"`; the violation was
  reported twice.
- #338: 1 — an alias silently shadowed a live id.
- #227: 1 — a cancelled run was not refused.
- #245: 0. #269: 0.
- #344: 1 — an irrelevant sha in an approval note stamped an unrelated story's finding
  `claimed-unverified`.
- #191: 2 — spec.md's own running example still named the workspace; the guard scanned `src/`
  only.
- #389: 4, over four rounds — the "synthetic" fixtures were the real bytes with two tokens
  renamed (a token-normalised diff was empty); the guard checked content but not file names;
  the guard knew one literal per workspace while the tree held other spellings (52 + 12 more
  after the first widening); and a commit message named a real identifier. The last two were
  found by the driver's own whole-tree grep, not by the reviewer — the reviewer's grep used the
  guard's regex and was blind to exactly what the guard was blind to.

Post-merge defects: 0. Merge CI: one `ci` red on #269's docs-only merge, on #237's own test
(92 s) — a data point on #237, not re-run.

## Follow-ups opened this cycle

- [#383](https://github.com/ederwii/tldr-experts/issues/383) — `emitFactsYaml` on an empty
  list writes `facts: null`.
- [#385](https://github.com/ederwii/tldr-experts/issues/385) — `tldrx gate`: one gate, one
  exit line, never through a pipe; zero tests is a refusal.
- [#386](https://github.com/ederwii/tldr-experts/issues/386) — `tldrx state`: a per-agent
  state record the harness can resume from.
- [#387](https://github.com/ederwii/tldr-experts/issues/387) — `tldrx hooks install`: a
  PreToolUse hook that refuses destructive commands outside the agent's own worktree.
- [#388](https://github.com/ederwii/tldr-experts/issues/388) — `gate --recount`: print the
  measured values behind pinned counts.
- [#389](https://github.com/ederwii/tldr-experts/issues/389) — shipped in this release (above).
