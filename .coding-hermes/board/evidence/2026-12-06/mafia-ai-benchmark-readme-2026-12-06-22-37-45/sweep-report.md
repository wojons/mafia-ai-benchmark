# mafia-ai-benchmark — README health sweep, tick mafia-ai-benchmark-readme-2026-12-06-22-37-45

Target: /home/kara/wojons/mafia-ai-benchmark
Audited tip at sweep start: 1506e0ed1df00eb952d85f7f39328fbe35d81837 (origin/main, clean)
Tip at filing: 988c558f848ad49bd5572722fe308a6ef6c64f86 — a sibling ops-lane tick
(mafia-ai-benchmark-ops-2026-12-06-22-37-45) landed two board-only commits mid-sweep
(6a49b460, 988c558f); README.md blob is identical at both tips
(19854d326ad808523d5618f7d5407b4628112a71), so every measurement below binds to both.
Lane: readme audit (skill coding-hermes-readme). No README/doc edit made by this lane.

## Baseline

- README.md last moved: eb608b5f (2026-11-25, board tick commit that also synced test counts)
- Last release: v1.4.0 (tag 8e807ad8, GitHub release 2026-11-26) — README predates the tag by
  one day but carries NO version claim (only pnpm 11.13.1 and Node >=20 references), so there
  is nothing to drift; CHANGELOG.md head is [Unreleased] over a filled 1.4.0 section.
- Prior README rows: 20 filed across 2026-10-19 and 2026-10-27 sweeps, ALL complete.
- Board at sweep start: clean, HEAD == origin/main, no prior delivery of this tick
  (no DuckBrain record, no event, no stand-in artifact).

## Check 1 — freshness: PASS (with the count-staleness exception filed as README-1-R3)

## Check 2 — documented commands EXECUTED (transcripts: cli-matrix.txt, runs-export.txt, counts-gate.txt)

| README line | command | result |
|---|---|---|
| 41 | pnpm install | rc=0, "Already up to date", 326ms |
| 54 | pnpm build | rc=0, turbo 4/4 (FULL TURBO cache) |
| 57 | pnpm --filter @mafia/server dev | live operator stack already serving: :3004/health 200 (uptime ~24h) |
| 60/63 | pnpm --filter @mafia/cli dev -- benchmark | rc=0, accumulated report, 5235 games |
| 216 | init --default | rc=0, nested config written |
| 219 | run config show | rc=0, reads back the init values |
| 222-224 | config set numPlayers 8 + show | rc=0, Players: 8 round-trips (README-9 fix held) |
| 230-235 | config set boguskey 5 | rc=1, rejected with the valid-key list (matches README) |
| 227/259 | config reset --force | rc=0, flat defaults written (matches README:242-261) |
| 263-269 | config reset (non-TTY, no --force) | rc=0 — README promises exit 130 => README-015 |
| 167-177 | run-game --help | rc=0, flags match the documented table |
| 302/303 | stats / list-games | rc=0 against live :3004 (5235 total games, 10 listed) |
| 306/330 | runs export <id> --data-dir <scratch> | rc=0, 166 events + header = 167 lines, index line appended |
| 372-378 | runs export again | rc=0, "Run file unchanged (already exported)", no duplicate index line |
| 456 | TEST_BASE_URL=... test:run | UNVERIFIED (would arm live-integration writes against the operator stack; README:465-470 warns exactly against this) |

## Check 2b — test counts (repeat-offender class): STALE — the repo's own gate fails

```
$ node scripts/sync-test-counts.mjs --check        # rc=1
[server] Tests  775 passed | 19 skipped (794)
[shared] Tests  426 passed (426)
[cli]    Tests  202 passed | 1 skipped (203)
[web]    Tests  104 passed (104)
--check: README is STALE at 12 site(s)
```

Live: 1527 collected (426 shared, 794 server, 203 CLI, 104 web), 1507 passing, 20 skipped.
README claims 1508 / 1488 passing at 12 sites (hero bullet :29, commands tables :394/:401-404,
running-tests block :445-448, coverage sentence :472-476, suite summary block :490-494,
arithmetic sentence :496, status line :577). Drift entered via the post-eb608b5f merges
(MAF-L1-FM-002/004/005, DF-055, OBS-006) which added ~19 tests without re-running the generator.
Filed as README-1-R3 (recurrence of README-1 / README-1-R2 / DOC-19).

## Check 2c — the count guard is not wired into CI

`grep -n 'test:counts\|sync-test-counts' .github/workflows/*.yml` -> no match. The generator
and its --check gate exist (built after README-1 / fixed under README-013) but nothing runs
them automatically, so the drift class keeps recurring (3rd recurrence). Filed as README-016.

## Check 3 — install path: PASS

pnpm install rc=0; pnpm build rc=0 (4/4); Node v22.22.3 satisfies engines >=20; pnpm 11.13.1
matches packageManager. QUICK_START.md prerequisite block unchanged since a7c0628.
Docker path: operator compose stack live — dashboard :5174 -> 200, api :3004/health -> 200
(stack is the operator's, not lane-started; it lags the tip and proves the documented
compose surface answers, not the current tree).

## Check 4 — structure: PASS

What/why/build/run/test/install-deploy/limits all answered in place. 16 H2 sections, no TOC
(contents_bullets=0) — judged not a defect at 581 lines with descriptive headings; not filed.
24+ fence lines paired (no swallowed ranges observed in the read).

## Check 5 — links / badges / drift

readme-link-check.py: 19 local links, 0 external, local_missing=0, rc=0. No badges.
Internal cross-references spot-checked: :271 pnpm-config note matches observed pnpm 11.13.1
behavior class; :309 note's error strings not re-executed this sweep (carried UNVERIFIED).

## Findings filed on the target board

| row | sev | finding |
|---|---|---|
| README-1-R3 | P4 | test counts stale at 12 sites; repo gate `sync-test-counts.mjs --check` exits 1 |
| README-015 | P5 | README:265-266 promises exit 130 for non-TTY `config reset`; measured exit 0 |
| README-016 | P4 | `test:counts --check` guard not wired into CI; drift recurs silently |

Markers (copied from the filed rows):

ch:trace row=README-1-R3 spec=none wave=none:serial-tick test=none:doc-audit-no-arm doc=README.md:29 prompt=/home/kara/.hermes/skills/coding-hermes/coding-hermes-readme/SKILL.md evidence=.coding-hermes/board/evidence/2026-12-06/mafia-ai-benchmark-readme-2026-12-06-22-37-45/counts-gate.txt witness=path@origin:README.md verdict=none:open-finding commit=none:open memory=/project/mafia-ai-benchmark/readme/2026-12-06-22-37-45

ch:trace row=README-015 spec=none wave=none:serial-tick test=none:doc-audit-no-arm doc=README.md:265 prompt=/home/kara/.hermes/skills/coding-hermes/coding-hermes-readme/SKILL.md evidence=.coding-hermes/board/evidence/2026-12-06/mafia-ai-benchmark-readme-2026-12-06-22-37-45/cli-matrix.txt witness=path@origin:README.md verdict=none:open-finding commit=none:open memory=/project/mafia-ai-benchmark/readme/2026-12-06-22-37-45

ch:trace row=README-016 spec=none wave=none:serial-tick test=none:doc-audit-no-arm doc=README.md:479 prompt=/home/kara/.hermes/skills/coding-hermes/coding-hermes-readme/SKILL.md evidence=.coding-hermes/board/evidence/2026-12-06/mafia-ai-benchmark-readme-2026-12-06-22-37-45/ci-wiring.txt witness=path@origin:README.md verdict=none:open-finding commit=none:open memory=/project/mafia-ai-benchmark/readme/2026-12-06-22-37-45

## UNVERIFIED

- TEST_BASE_URL live-integration arm (would write games to the operator stack; README itself
  warns against pinning a stack whose data matters).
- `pnpm --filter @mafia/cli game:run` full game execution (spends LLM tokens; --help verified).
- README:309 note's quoted pnpm error strings (carried from the 2026-10-27 sweep, not re-run).
- `runs backfill` full-corpus run (single-game export + idempotency verified instead).
- Docker rebuild-from-clean (operator stack reused; no image rebuild performed).
- Screenshots vs current UI render (not compared this sweep).

## Board-write boundary

This lane wrote: 3 rows (README-1-R3, README-015, README-016), 1 audit event, this evidence
directory. It did NOT touch README.md or any doc, and did not amend any existing row.
Inherited board state disclosed: `boardctl validate` FAILs at the published tip with 1 error
(board.jsonl line 1: EOF) + 385 legacy warnings, all pre-existing; this lane added none.
Doc-severity re-triage census: 39 doc rows, 0 pending, no P1-P3 re-triage candidates.
