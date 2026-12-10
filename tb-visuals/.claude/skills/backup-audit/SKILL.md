---
name: backup-audit
description: Weekly 3-2-1 backup audit for TB Visuals. Checks that every job exists on copy 2 (local backup) with matching checksums, records the last offsite and Lightroom catalog backup dates, asks for the monthly restore test, and logs the result. Use weekly, or when the user asks "are my backups OK", "backup check".
---

# Backup audit

The backup software copies. This skill only verifies and reports. Copy 2 = the nightly mirror of the whole work folder (not the import copy 2a).

## Read first

The storage table in `CLAUDE.md` (paths of copy 1, copy 2, offsite service, catalog backup folder) and `_system/catalog.csv` (list of jobs).

## Do

1. Copy 2 reachable AND its root holds `_tb-copy2.txt`? Not connected or no marker (drive letters change) = wrong drive: say so and stop
2. For every job in `10_jobs/` and `90_archive/`:
   - exists on copy 2 at the same relative path? same file count and total size for the whole job folder?
   - hash check against `_meta/manifest.csv`: ALL files for jobs from the last 30 days; 20 random raw files for older jobs
   - job without `_meta/manifest.csv` -> flag `no-manifest` (run ingest or check-content to make one)
3. Copy 2 freshness: newest file date on copy 2 vs copy 1 (warn if more than {{2}} days behind)
4. Offsite: ask the user for the "last backed up" date shown by the offsite app (or read it from its log if the path is in CLAUDE.md). Warn if more than {{3}} days old. For every wedding ingested since the last audit: offsite done after its ingest date? Then say per wedding "cards may be reused"; otherwise "keep the cards"
5. Lightroom catalog + Resolve project backups: newest backup in their backup folders; warn if older than {{7}} days or on the same drive as the catalog/database
6. Monthly (first audit of the month): ask the user to restore one random file chosen by Claude from the offsite copy into `00_inbox/restore-test/`, then compare its hash with the job's _meta/manifest.csv. Log pass/fail
7. Disk space: free space on copy 1 and copy 2; warn under {{15}}%
8. Append one row to `_system/backup-log.csv` (check = `backup-audit`, result = GREEN / ORANGE / RED, jobs_checked_count = number, job IDs with problems in notes)

## Output

A 5-line status: copy 2 / offsite / catalog / restore test / disk space, each GREEN / ORANGE / RED, then the fixes in order of risk.

## Never

- Never copy, delete or "repair" files on any backup. Report and let the user act
