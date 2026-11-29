# Delivery 4 — acceptance-script arm (records-only duplicate fire)

Tick: mafia-ai-benchmark-dogfood-2026-11-29-20-47-58
Fire: delivery 4 (dispatch 22:08:07Z; prior dispatches 20:48:08 / 21:23:29 / 21:55:18Z,
all four inbound messages in one gateway session ca560eeb-de31-4ebe-ad27-8a75e99cf40c)
Tested HEAD: db198e35 (== origin/main, parity 0/0, clean tree; product delta
a8a22e72..HEAD outside .coding-hermes = 0 files)

## Why this arm

Deliveries 1-3 of this tick already drove: per-run export + static site generation
+ integrity report (1), read-only stats/report/compare/dashboard/metrics timings and
the avgDuration CSV contract (2), nothing (3). The only documented product surface
none of them touched is the repo's own acceptance script
`scripts/e2e-smoke-test.sh` — wired into CI at `.github/workflows/ci.yml:156` and the
verification step of `.memory-bank/END_TO_END_PLAN.md:203`.

## Method

```
git -C /home/kara/wojons/mafia-ai-benchmark archive --format=tar -o head.tar HEAD
tar -xf head.tar -C repo            # scratch copy: no .git, no .env, no node_modules
cd repo
/usr/bin/time -f 'WALL=%e MAXRSS=%MKB' bash scripts/e2e-smoke-test.sh   # cold
/usr/bin/time -f 'WALL=%e MAXRSS=%MKB' bash scripts/e2e-smoke-test.sh   # warm
```

## Result: PASS, twice

cold (e2e-cold.log): rc=0, WALL=19.53s, MAXRSS=1050860KB
  - pnpm install --frozen-lockfile: "Done in 1.7s" (resolved 583, reused 579, downloaded 0)
  - turbo build: 4/4 tasks (web "built in 5.88s")
  - assertions: "GET /health - 200 (3ms)" x2 (the script's `grep -q healthy` passed),
    "POST /api/v1/games - 201 (6ms)", "GET /api/v1/games - 200 (2ms)",
    "GET /api/v1/models - 200 (658ms)", "✅ E2E smoke test passed"

warm (e2e-warm.log): rc=0, WALL=3.91s, MAXRSS=192128KB
  - pnpm install: "Done in 836ms"; build replayed from turbo cache; same 4 assertions
  - final line identical: "✅ E2E smoke test passed"

## Real-use observations (no finding filed)

- A config-less `POST /api/v1/games {}` now plays to completion as canned mock in
  ~0.5s and is explicitly marked: "MOCK GAME FLAGGED: zero real tokens across 1
  per-model + 0 per-player usage row(s) — every provider call fell back to canned
  mock (DF-MAFIA-AI-BENCHMARK-12); excluded from win stats." The historical
  mock-pollution path is closed.
- Attribution is refused for that game: "ATTRIBUTION REFUSED (MAF-INIT-001) ...
  players row NOT persisted" — 0 player rows for a game with no config-named model.
- The script has no cleanup step; it leaves `data/test-smoke.db` (324K) in the
  working tree. That path is covered by `.gitignore:28 data/`, so the checkout is
  not dirtied; recorded as a behavior, not filed (documented use is CI, where the
  file is disposable).

## Residue / isolation

- Scratch tree: /home/kara/.hermes/cache/scratch/mafia-dogfood-20261129/d4 (783M,
  node_modules + archive; 24h prune, not committed).
- Real checkout: `git status --porcelain` empty before and after the arm.
- Port 3099 free after the run (`ss -lntp` no listener); the script's own trap
  kills the server.

## Install leg

Explicit SKIPPED-install-bunker, re-verified not silent:
`bunker-qa.sh status` at 2026-11-29T22:25:25Z -> "server bunker-mvp /
bunkerd=active docker=yes act=no". No clean act battery possible; the skip class is
owned by DF-MAFIA-AI-BENCHMARK-51, so no duplicate row was minted.

## Rows

None filed — the arm passed and the AC-pin decay check (ac-pin-decay.txt) found both
pending rows' anchors and live behavior intact.
