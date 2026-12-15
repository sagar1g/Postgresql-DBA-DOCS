# PostgreSQL WAL Archive Failure: Incident Note

**Date:** 2026-12-14
**Status:** Resolved
**Impact:** WAL archiving blocked; WAL files queued up in `pg_wal`

---

## Error

```text
2026-12-14 12:13:37 IST[1884]:[71424-1] LOG:  archive command failed with exit code 1
2026-12-14 12:13:37 IST[1884]:[71425-1] DETAIL:  The failed archive command was: test ! -f /backup/archive/000000010000000B000000F3 && cp pg_wal/000000010000000B000000F3 ...
```

## Root cause

- **An incomplete copy of the WAL file was present in `/backup/archive`**, dated 7 Dec 11:15.
- **Its size was 14,942,208 bytes instead of 16,777,216.**
- `archive_command` starts with `test ! -f`, which **refuses to overwrite an existing file**, so every retry failed.
- WAL is archived in order, so **all later files queued up in `pg_wal`** ...
- The partial file was most likely left by an interrupted copy. **The exact reason for the interruption has not been confirmed.**

## Resolution

1. Confirmed that `postgres` can write to the archive folder and that `/backup` was not full (**56% used**).
2. Compared the two files and found the **archived copy was truncated**.
3. Renamed it to `000000010000000B000000F3.old`.
4. **PostgreSQL automatically retried and archived the full 16 MB file.**

## Commands used

Confirm the WAL file exists in the archive and compare it with the original:

```bash
cd $(psql -Atc "show data_directory")
F=000000010000000B000000F3
ls -l pg_wal/$F /backup/archive/$F
cmp pg_wal/$F /backup/archive/$F && echo SAME || echo "NOT SAME or missing"
df -h /backup/archive
```

**Result:** `NOT SAME or missing`, because of a size difference.

Fix:

```bash
mv /backup/archive/$F /backup/archive/$F.old
```

## Verification

```sql
SELECT archived_count, last_archived_wal, last_archived_time,
       failed_count, last_failed_wal, last_failed_time
FROM pg_stat_archiver;
```

**Expected:** `last_archived_wal` advances and no new failures appear.

```bash
ls -l /backup/archive/$F
```

**Expected size:** 16,777,216 bytes.

## Prevention (recommended changes)

**1. Make archive_command write atomically**, so an interrupted copy never leaves a partial file under the final name:

```conf
archive_command = 'test ! -f /backup/archive/%f && cp %p /backup/archive/%f.tmp && mv /backup/archive/%f.tmp /backup/archive/%f'
```

Apply with `SELECT pg_reload_conf();` (no restart needed).

**2. Alert on archive failures.** Check `pg_stat_archiver.failed_count` and `last_failed_time` from monitoring (Nagios), and alert when `last_archived_time` is older than a few minutes.

**3. Monitor `pg_wal` size and `/backup` usage.** A stuck archiver fills the WAL disk.

**4. Consider a dedicated backup tool** such as pgBackRest or WAL-G, which handles partial files, checksums and retention.

**5. Move `.old` files out of the archive directory** after review, to keep the archive clean.
