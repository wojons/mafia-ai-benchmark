# Dogfood delivery 5 — CLI benchmark surface

Tick: mafia-ai-benchmark-dogfood-2026-11-29-20-47-58 (delivery 5, dispatch 2026-11-29T22:28:03Z)
Tested product HEAD: 3fdb4024f5852184bfa6080536928cade0b54401 (== origin/main; product delta vs a8a22e72 outside .coding-hermes = 0 files)
Live deployment: http://127.0.0.1:3004 (health 200 @22:49:30Z, uptime 1161s — container recreated ~22:30Z by deploy-refresh)

## Why this arm

`mafiactl benchmark` is documented at README.md:301 ("Show accumulated report"); the
`benchmark export` subcommand is help-documented. Neither had been driven by any prior
delivery of this tick (d1: runs export + HTTP export/site; d2: HTTP stats/report/compare/dashboard;
d3: records-only; d4: scripts/e2e-smoke-test.sh). This arm also live-verifies the closed fix
MAF-L1-FM-004 (benchmark parent option shadowing, commit b20647b, judged PASS).

## Commands and results (run from the real checkout, output to scratch)

1. `pnpm --filter @mafia/cli dev -- benchmark` (documented, README:301)
   - rc=0; fetch `http://localhost:3004/api/v1/benchmark/report` (the parent's own --server default)
   - transcript: report-warm.out (see NOTES summary below); wall=0.90s user=0.90 sys=0.21 maxrss=139420KB
   - renders Summary (5151 games / 4462 completed / avg 2m 23s), per-model table, the
     "Unattributed legacy usage (not comparable)" block, Winner banner and Recommendations.

2. `pnpm --filter @mafia/cli dev -- benchmark export --games 3 --format csv --server http://127.0.0.1:3004`
   - rc=0; fetch URL **http://127.0.0.1:3004/api/v1/benchmark/export?format=csv&games=3** (see export-games3.time)
   - cold wall=3.98s user=1.02 sys=0.22 maxrss=139312KB; 1168-line CSV (summary + per-game + head-to-head)
   - warm wall=2.74s user=0.86 sys=0.18 maxrss=140012KB, byte-identical 1168 lines
   - This is MAF-L1-FM-004's gate arm and it PASSES: --server, --games and --format all reach the subcommand fetch.

3. Negative control, subcommand placement:
   `benchmark export --games 3 --format csv --server http://127.0.0.1:3099`
   - rc=1, "Cannot connect to server at http://127.0.0.1:3099" (export-deadport-sub.out)
   - proves the subcommand-region --server is honored (not silently defaulted).

4. Parent-region placement:
   `benchmark --server http://127.0.0.1:3099 export --games 3 --format csv`
   - rc=0; fetch URL **http://localhost:3004/api/v1/benchmark/export?format=csv&games=3**
     (parent-placement-export-url.txt) — the parent-region --server is NOT inherited by export.
   - Control that resolves the semantics: `benchmark --server http://127.0.0.1:3099` (parent action)
     -> rc=1 "Cannot connect to server at http://127.0.0.1:3099"
     (report-deadport-parentregion.out) — the parent DOES consume and use its own --server.
   - Conclusion: coherent commander positional semantics, pinned deliberately by
     apps/cli/src/__tests__/export.test.ts:254-262 ("parent-region --server stays on the
     benchmark parent ... applied, not swallowed, not leaked"). The CLI prints the URL it
     actually fetches, so the placement is visible to a user. Not filed as a row.

## Real-use observations already owned by the board (no new rows)

- Winner banner crowns a 1-game sample ("OPENAI/gpt-4o, 100.0% win rate, 1 games") and the same
  model appears as two case-variant rows (openai/gpt-4o 99 games vs OPENAI/gpt-4o 1). Both the
  sample-size banner wart and model-key fragmentation are on the board already
  (mafiactl presentation warts row; model-key fragmentation P2). Not re-filed.
- Unattributed legacy usage is explicitly excluded from rankings (MAF-INIT-001 guard live).

## AC-pin decay check (both pending rows filed by earlier fires of this tick)

- DF-MAFIA-AI-BENCHMARK-056: anchors intact — specs/api-specs.md:186-189 sample shows
  "startedAt": "...", :213 states createdAt/startedAt/endedAt are ISO-8601 strings (no nullable
  language); live `GET /api/v1/games?status=ENDED&limit=1` -> 1a85839a startedAt=null,
  duration=163260. Still live.
- MAF-GAP-026-R2: anchors intact — /api/v1/benchmark/export?format=csv prints
  "Avg Duration (ms),143" above per-game "Duration (ms)" rows (160999 ms); the sibling
  /api/v1/benchmark/report?format=csv prints "Avg Duration (s),143". Still live.

## Install leg — SKIPPED-install-bunker (explicit, not silent)

`bash ~/.hermes/scripts/bunker-qa.sh status` @2026-11-29T22:52:31Z:
`bunkerd=active docker=yes act=no uidmap=yes`, server bunker-mvp. act=no means the ephemeral
fresh-install/CI battery cannot complete; this is the known skip class owned by
DF-MAFIA-AI-BENCHMARK-51 ("SKIPPED-install-bunker: ... act=no"). No duplicate row minted, no
battery launched.

## Performance

CLI operations measured warm and cold with /usr/bin/time: report 0.90s warm (fetch+render),
export 2.74s warm / 3.98s cold for a 1168-line CSV including ~1s tsx startup. Nothing here is
slow enough for a user to notice; no PERF row filed (dashboard/stats band stays owned by
PERF-MAFIA-007/009). Files: export-games3.time, report-warm.time.

## Board gates at close

tasks.jsonl 300 rows, events.jsonl 994 events, duplicate ids 0. Both tick rows present in the
committed blob at origin tip (DF-MAFIA-AI-BENCHMARK-056, MAF-GAP-026-R2; task_created events
948 + DF-056's event lines). `boardctl validate --fail-on dangling-dep` -> FAIL (1 error,
385 warnings), the pre-existing board.jsonl line-1 EOF baseline; unchanged, no board writes.

## Residue

Real checkout `git status --porcelain` clean before the probes; re-checked at close (this
evidence dir + the log entry are the only additions). One stray rig file outside the repo:
/tmp/mafia-fire5-time.txt (533 bytes, warm-export timing; deletion was not approved). Scratch
tree /home/kara/.hermes/cache/scratch/mafia-dogfood-20261129-fire5 left for the 24h prune.
No service or data mutation; game 1a85839a was read only.
