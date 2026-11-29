# Dogfood fire 2 probes — tick mafia-ai-benchmark-dogfood-2026-11-29-20-47-58

Fire 2 of 2 dispatches on one gateway label (dispatch 1: 2026-11-29 20:48:08 UTC,
dispatch 2: 21:23:29 UTC). Records-only duplicate delivery per the dogfood
duplicate-delivery doctrine: product delta zero → no re-walk; verification +
decay check + one untouched surface + repairs.

## Provenance

- Canonical repo: /home/kara/wojons/mafia-ai-benchmark
- HEAD == origin/main == a80561211923a90edfca9649099578b96fcc09d0 (parity 0/0,
  verified via `git rev-list --left-right --count origin/main..main` = 0/0 after fetch)
- Deployment: .deploy-stamp = c0cbe3c59ff51a3b16ef9fda168d14849bdd9154 = the exact
  HEAD delivery 1 measured; containers mafia-ai-benchmark-server-1/web-1 Up 3 days
  (healthy). Same stack, same process delivery 1 probed.
- Product delta c0cbe3c5..a8056121 outside .coding-hermes = 0 files.

## Delivery-1 landed-state verification (all in the committed blob a8056121)

- DF-MAFIA-AI-BENCHMARK-056 row: 1 hit in `git show a8056121:.coding-hermes/board/tasks.jsonl`
- Paired events 945 (task_created 21:16:13Z) + 946 (title correction 21:16:45Z) in events.jsonl
- dogfood-log 2026-11-29 entry: 1 hit in `git show a8056121:.coding-hermes/dogfood-log.md`
- DuckBrain record (namespace mafia-benchmark): key
  /dogfood/2026-11-29/mafia-ai-benchmark-dogfood-2026-11-29-20-47-58 — id
  1a3e1154-1564-44e2-957e-7a74a34a8f68, domain event, author
  totalwindupflightsystems@gmail.com, attributes complete (tested_head, close_commit,
  finding, install, performance, artifact). Memory leg of delivery 1: LANDED.

## AC-pin decay check on DF-MAFIA-AI-BENCHMARK-056 (the one pending row delivery 1 filed)

Code anchors at HEAD a8056121 — both pins verbatim intact:

- specs/api-specs.md:186-189 sample still shows populated startedAt/duration
  ("duration": 131032 for a 16:27:50→16:30:02 span, i.e. ms) and :213 still states
  "createdAt/startedAt/endedAt are ISO-8601 strings" with no nullable legacy semantics.
- apps/cli/src/runs-format.ts:114 still: `started_at: game.startedAt ?? game.createdAt ?? null`.

Live re-proof on the running stack (21:26-21:28Z) — pins reproduce, and on a row that
is NOT legacy:

- `GET /api/v1/games?status=ENDED&limit=1` → newest ENDED game 1a85839a-29d9-4f5d-8152-e41fbf964a20,
  createdAt 2026-11-29T21:09:48.657Z (15 minutes before the probe — brand-new, not a
  legacy row), startedAt=null, duration=163260.
- `GET /api/v1/games/1a85839a-...` → status=ENDED, startedAt=null, duration=null.

Strengthening observation for the foreman: DF-056's title says "legacy ENDED games",
but the class reproduces on a game created minutes ago — the population is not
legacy-only; every ENDED row in this deployment serves startedAt:null.

## Surface walk — read-only API trio + /metrics (the surfaces delivery 1 did not touch)

Timings (curl time_total):

- GET /api/v1/stats: 2.112884 s (first hit after watermark TTL bust), then 0.009600 s
  and 0.002106 s (cache hits)
- GET /api/v1/benchmark/report: 2.094587 s (same TTL-bust shape)
- GET /api/v1/dashboard: 0.975386 s
- GET /api/v1/benchmark/compare (bare): 0.019947 s, HTTP 200
- Known band, nothing new fileable: the ~2 s first-hit/then-milliseconds shape is the
  PERF-MAFIA-7 memoization + PERF-MAFIA-009 watermark-recompute class, already owned
  by filed rows.

Trustworthiness identity checks — ALL HOLD at 5,151 total games:

- /api/v1/stats: totalGames 5151, completedGames 4462, activeGames 0,
  mafiaWins 102 + townWins 4360 = 4462 = completedGames (DF-41 identity holds)
- /api/v1/benchmark/report summary: totalGames 5151 = completedGames 4462 + mockGames 483
  + inProgress 0 + failedGames 0 + cancelledGames 206 (DF-41-R2 population declaration
  holds); mafiaWinRate 0.02285970416853429 = 102/4462; activeGames 0 agrees with stats
  and with the IN_PROGRESS list (DF-23 counting half holds; the 10-27 ghost population
  is gone — its ids now serve as CANCELLED with endedAt 2026-10-28)
- /metrics: mafia_game_active 0; mafia_game_ended_total{outcome="completed",provider="openai"} 3754

## NEW verified finding — avgDuration unit contract split (filed as MAF-GAP-026-R2)

Live at c0cbe3c5 stack, 21:27Z:

- /api/v1/benchmark/report .data.summary.avgDuration = 143 (unitless JSON field)
- Game rows on the same API carry duration in ms (1a85839a → 163260 ms ≈ 163 s;
  spec sample 131032 ms = 132 s) — a 143 ms mean game is physically impossible, so
  the summary value is SECONDS (143 s ≈ the real per-game band).
- The project's own diagnostics agree: docs/dogfood/diagnostics.md:242
  "`avgDuration` sane (174 s) — MAF-GAP-026 holds."
- Mechanism — the two exporters label the SAME field with CONTRADICTORY units:
  - apps/server/src/services/stats-collector/index.ts:1679 (exportCSV, served by
    GET /api/v1/benchmark/report?format=csv, routes/benchmark.ts:49):
    `Avg Duration (s)` — correct.
  - apps/server/src/services/stats-collector/index.ts:1950 (exportReportCSV, served by
    GET /api/v1/benchmark/export, routes/benchmark.ts:75):
    `Avg Duration (ms)` — wrong by 1000x; the per-game column two lines below
    (:1956 `Duration (ms)`) is genuinely ms, so one CSV block mixes units.
- specs/api-specs.md serves avgDuration in samples (:784 "avgDuration": 197,
  :995/:1099/:1185 "avgDuration": 150) without stating any unit.
- Class note: closed row MAF-GAP-026 (complete, closed 2026-08-10) owned the
  absurd-VALUE half of this field (248301 "~69h"); the number is fixed but the
  unit LABEL/contract split is the residual — filed as recurrence MAF-GAP-026-R2.

## Install leg (ephemeral bunker) — SKIPPED, re-verified not silent

- Delivery 1 (20:54:52Z): bunker-qa status → bunkerd=active docker=yes act=no → skip.
- Fire 2 re-check (21:34:10Z): `bash ~/.hermes/scripts/bunker-qa.sh status` →
  "BUNKER QA — 2026-11-29T21:34:10Z — server bunker-mvp / bunkerd=active docker=yes
  act=no uidmap=yes". act=no persists; no clean act battery can run. Existing
  DF-MAFIA-AI-BENCHMARK-51 owns the skip class; no duplicate row minted.

## Residue scan

- `ps -eo pid,lstart,cmd | grep -iE "mafia|mafiactl" | grep -v grep` → zero hits
  (self-match excluded).
- Listeners :3004 / :5174 (IPv4+IPv6) = the project's own compose deployment named in
  every prior dogfood entry; left running.
- `git status --porcelain` at fire-2 start: only the untracked evidence dir created by
  this fire. No sibling writer in flight; delivery 1's closeout (commit 21:20:58Z,
  push verified, parity 0/0) was complete before this fire's writes.

## Repeated-dispatch classification

Two dispatches of one scheduler tick label on one gateway chat. Delivery 1 completed
the full loop (row + events + log + memory + push). Dispatch defect class is owned by
the lane that emits the tick label, not a product defect — named here, never filed on
the product board.
