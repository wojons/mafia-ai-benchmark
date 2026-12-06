# Backup cadence operational check

Tick: mafia-ai-benchmark-ops-2026-12-06-22-37-45
Row: MAF-GAP-076 (already complete; cadence follow-up only)
Measured published head: 1506e0ed1df00eb952d85f7f39328fbe35d81837
Measured at: 2026-12-06 22:41 UTC

`tail -n 18 /mnt/bulk/hermes-backups/mafia-db/backup.log`: daily BACKUP OK entries for November 28 through December 6; latest 20261206-093004, 234397696 bytes, games=5229, token_usage=27302, events=237679, in-container-sqlite-backup.
`ls -lh /mnt/bulk/hermes-backups/mafia-db/mafia-20261206-093004*`: DB 224M and JSON manifest 1.6K present.
`sha256sum /mnt/bulk/hermes-backups/mafia-db/mafia-20261206-093004.db`: 80233fa78f81e6317319549a70e5fe63cf71e20f11639c7c01d3f2f6922b637a; prefix matches log.
`curl -sS -m 5 -o /dev/null -w 'health_http=%{http_code}\n' http://127.0.0.1:3004/health`: health_http=200.
`docker ps --filter name=mafia --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'`: server up 24 hours (healthy); web up 24 hours.
`df -h /mnt/bulk/hermes-backups/mafia-db`: /dev/sdc2 3.6T size, 612G used, 3.0T available, 17% used.

This is a read-only cadence and presence check, not a restore rehearsal or proof of off-host backup. No backup was triggered, no container restarted, and no schedule or cleanup changed. Previous completion is not regraded by this audit.
