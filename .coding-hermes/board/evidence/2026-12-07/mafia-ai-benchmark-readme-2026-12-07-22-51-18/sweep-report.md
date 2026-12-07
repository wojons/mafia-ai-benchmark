# README health sweep — mafia-ai-benchmark-readme-2026-12-07-22-51-18

Tip audited: e2c2b102676bd6f8763ca813d8b427419c7f8ae7 (HEAD == origin/main).
README.md content sha256 at tip: 076fd78bad321661a67e7b8e20304824d52b3bc6584acfc2cbb34e0f9b14f658
(identical in the published blob, the canonical checkout, and the stranger clone).

## Arms executed (transcripts beside this report)

- probe-fast.txt: identity refs; release surface (tag v1.4.0 + release object exist,
  repo public, default main; VERSION + all 5 package.json = 1.4.0);
  `run-game --help` matches README:167-177 exactly; `pnpm --filter @mafia/cli game:run`
  (README:300,557) is no longer a no-op — it prints the config table and prompts
  (README-3 fix holds); `benchmark --help` default models match README:62;
  stats/list-games run directly as scripts (README:309 accurate);
  `runs --help` / `runs export --help` match README:306-307,330-331;
  the pnpm-config interception note (README:271,309) verified verbatim
  (`[ERROR] Unknown option: 'recursive'`, exit 1, pnpm 11.13.1);
  anchors 2/2 OK; links 19 local / 0 missing / 0 external;
  structure census clean (no TOC is the doc's shape, not drift);
  doc-severity census: 47 doc rows, 8 pending, none below the P4/P5 ceiling,
  no pre-cutoff re-triage candidates.
- probe-testcounts.txt: `node scripts/sync-test-counts.mjs --check` exits 1 —
  12 stale sites; live suites 1527 (426 shared, 794 server, 203 cli, 104 web),
  1507 passing, 20 skipped; README still claims 1508/1488. README-1-R3 premise
  reproduces exactly (identical numbers to the filing reading).
- probe-stranger.txt: stranger install from the public remote — clone, `pnpm install`
  (3.2s), `pnpm build` (4/4), `init --default` lands `apps/cli/mafia.config.json`
  exactly as README:196 documents, `config show` / `config set numPlayers 8` ->
  `Players: 8` round-trip (README:222-224), `config reset --force` prints
  `✓ Configuration reset to defaults` (README:259-261), and the built CLI's
  non-TTY reset without --force prints the prompt, writes nothing, and exits 130
  exactly as README:263-269 documents (README-015's correction holds).
- Live surface: http://localhost:3004/health -> 200 healthy JSON;
  http://localhost:5174/ -> 200 (README:81-82 accurate).
- Images: docs/screenshots/mafia-hero.jpg + mafia-webui.png both present.
- README-016 premise re-probed: no .github/workflows/*.yml references
  sync-test-counts / test:counts — still live.

## New findings

None. Every executed arm matched the published README. The one live defect class
(stale test counts) is already owned by pending README-1-R3; CI-wiring gap by
README-016. Still-live notes appended to both rows this tick.

## Unverified arms (with reasons)

- `docker compose up -d --build` (README:78): would rebuild the live operator
  stack; documented endpoints probed live instead (:3004/:5174 both 200).
- `pnpm --filter @mafia/server dev` (README:57): host :3004 is held by the live
  stack; a second bind would collide. Serving path witnessed live.
- `TEST_BASE_URL=... pnpm --filter @mafia/server test:run` (README:456): writes
  real games into the operator DB by the README's own warning; not run.
- `pnpm test:counts` rewrite side (README:479): writes README.md; the `--check`
  half was executed and failed loudly as designed.
- Full `game:run` (README:300): spends real LLM money; prompt UI verified to the
  confirmation prompt.
- `runs export/backfill` against the live server (README:330-331): writes the
  corpus; `--help` shape verified only.

Validator: pre-write baseline FAIL 1 error (board.jsonl line 1 EOF, inherited)
+ 385 legacy warnings — identical to the 2026-12-06 sweep's baseline.
