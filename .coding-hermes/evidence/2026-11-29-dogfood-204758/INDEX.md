# INDEX — evidence for tick mafia-ai-benchmark-dogfood-2026-11-29-20-47-58

Two fires on one scheduler label. Delivery 1 (dispatch 20:48:08 UTC) ran the real-use
walk and filed DF-MAFIA-AI-BENCHMARK-056 (close commit a8056121, pushed). Fire 2
(dispatch 21:23:29 UTC) is the records-only duplicate: verification, AC-pin decay
check, one untouched surface walk, and repairs.

## delivery1-salvage/ — byte copies from /home/kara/.hermes/cache/scratch/mafia-dogfood-20261129/

Scratch entries idle 24h are pruned and row DF-056 cites that path in its evidence
artifacts, so the probe evidence is preserved here before it rots. 27 files copied
byte-for-byte on 2026-11-29 ~21:35Z: DF-MAFIA-AI-BENCHMARK-056-ac.txt and
-evidence.txt (the row's cited evidence), bunker-status-close.out (delivery 1's
act=no reading), commit-message.txt / commit.out / create.out / push.out /
validate-before.out / validate-after.out / update.out (delivery 1's own write-path
proofs), export1/export2 + sitegen + integrity + league-dry + league-invalid
(.out/.err — the real-use probe outputs), fetch.out, run-log-entry.txt.

NOT salvaged, by policy (disclosed, not hidden):

- live.db (205 MB copy of the production DB) — real-data rule: never committed.
- runs/ (exported corpus) and site/ (generated site) — bulk artifacts; the row and
  log entry record their measured properties (430 events, 0.94s/0.83s idempotent
  export, 0.40s sitegen, zero runtime API references). They prune with scratch.
- state/, events-working.jsonl (929 KB), tasks-working.jsonl, log-before.md —
  delivery 1's working copies; the committed tree (a8056121) is authoritative for
  board/log state.
- No transformations of any kind: these are byte copies (cp, no edits). The row's
  evidence pointer at the scratch path stays as filed; this directory is the
  durable copy, not a rewrite of the row.

## fire2-probes.md — this fire's probes

Provenance, delivery-1 landed-state verification, DF-056 AC-pin decay check (pins
intact; class reproduces on a non-legacy row created 21:09Z), the read-only
stats/report/compare/dashboard/metrics surface walk (timings + identity checks all
hold at 5,151 games), the new avgDuration unit-contract finding (MAF-GAP-026-R2),
install-leg SKIPPED re-verification (act=no at 21:34:10Z), residue scan, and the
repeated-dispatch classification.
