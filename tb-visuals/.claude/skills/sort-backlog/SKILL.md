---
name: sort-backlog
description: Sort existing, unstructured content (old drives, Downloads, card dumps, 00_inbox) into the TB Visuals job structure, safely and job by job, with checksums and an undo list. Use once for the backlog, and whenever loose content shows up: "sort my old footage", "opruimen", "zet dit in de structuur".
---

# Sort backlog

Slow and safe beats fast. One job at a time.

## 0. Preconditions

- `backup-audit` must be GREEN for the source drive or a fresh full backup of it must exist. Not so: stop and say why
- `ffprobe` and `exiftool` available

## 1. Inventory (read only)

Scan the source folder(s) the user names. For every media file: path, size, type, device (exiftool Model), date taken (EXIF/QuickTime CreateDate; fall back to file date and mark `date_guessed`), GPS present, SHA-256 (for duplicates). Write `00_inbox/_backlog/inventory_YYYY-MM-DD.csv`.
Report: total GB, files per type/device, date range, duplicates (same hash), files without a usable date.

## 2. Propose jobs

Cluster by date (a wedding = one day, sometimes two; gap > {{6}} h = new cluster) + device + original folder name + GPS (same place). Second-shooter and recorder files of the same day belong to the same job. For each cluster propose a job_id (`YYYY-MM-DD_<client?>_<place?>`) and ask the user for the client/address where unknown. Unknown stays `onbekend`, never invented.
Write `00_inbox/_backlog/plan_YYYY-MM-DD.csv`: `source_path,target_path,sha256,action(move|copy),reason`
- target = `10_jobs/YYYY/<job_id>/01_raw/<video|foto|audio>/<device-code>/<name>` or `01_raw/drone/<name>` (device code from exiftool Model via `_system/gear.md`; unknown device = `onbekend`) (sidecars with their file); exports found in the backlog go to `03_export/`
- Photo names: ask first whether these photos are already in a Lightroom catalog. Not in a catalog: target name per `_system/naming.md` (`YYYYMMDD-HHMMSS_<cam>_<nnnn>`, from EXIF; no capture time = keep the old name). In a catalog: keep the name (rename later inside Lightroom). Video always keeps its name
- Same drive = `move`; other drive = `copy`
- Duplicates: keep one, list the others under `00_inbox/_to-delete/` as proposal only

## 3. Execute (per job, after OK on that job)

1. Do the moves/copies of that job only
2. Hash every target and compare with the inventory. Any mismatch = stop, report
3. Write `_meta/manifest.csv` for the job and `_undo_YYYY-MM-DD.csv` in `00_inbox/_backlog/`
4. Copies: the source stays; tell the user it can be removed once backup-audit is GREEN
5. Offer `check-content` + `label-content` for the job

## Never

- Never delete. Never rename video, or photos that are in a Lightroom catalog. Never merge two jobs without asking
- Never guess a client or address; ask or use `onbekend`
