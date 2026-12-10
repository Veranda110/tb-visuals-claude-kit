---
name: ingest
description: Bring a memory card (camera, drone, FPV, audio) into the TB Visuals structure and verify it. Creates the job folder if needed, checks every file against the card with SHA-256, writes _meta/manifest.csv and says whether the card may be formatted. Use after a shoot, or when the user says "ingest", "kaart inladen", "may I format the card".
---

# Ingest

Claude does NOT copy the card. The user imports (Lightroom/Photo Mechanic/Explorer/Finder) into the job folder, with a second copy to copy 2a. Claude creates the folder, then verifies.

## 1. Job folder

1. Ask: shoot date, client, address/project (skip if the job exists). Build `YYYY-MM-DD_<client>_<address>` with `_system/naming.md`
2. Not there yet: recreate the folder tree of `40_templates/job-template/` (folders only, no `.keep` files) in `10_jobs/YYYY/` and copy `05_admin/brief.md`
3. Tell the user where to import: photos -> `01_raw/foto` (Lightroom import with the rename template from `_system/naming.md`), camera video -> `01_raw/video`, drone -> `01_raw/drone`, audio -> `01_raw/audio` (video/drone/audio with Explorer/Finder, so sidecars .XML/.SRT/.LRF come along). Wait until they say the import is done
4. Photos not renamed at import? Offer the exiftool rename (only now, before Lightroom sees them): show the old -> new list first, after OK run it on copy 1 AND copy 2a identically, write `_undo_YYYY-MM-DD.csv`. Device code from `_system/gear.md`. Hashes do not change by renaming

## 2. Verify

Ask for the card ROOT (e.g. `F:\`, `/Volumes/Untitled`), not just DCIM: camera video often lives under `PRIVATE/` (see `_system/gear.md`). And the folder of THIS import on copy 2a.

1. List all card files recursively; ignore `.Trashes`, `System Volume Information`, `.DS_Store`, `.Spotlight-V100`
2. Match each card file to `01_raw/**` by name + size; renamed photos (expected, see naming.md) are matched by hash. Converted to DNG on import = cannot be matched: advise importing as the camera format
3. SHA-256 for every file on card, copy 1 and copy 2a: Windows `Get-FileHash -Algorithm SHA256`, Mac `shasum -a 256`. Report progress every 50 files
4. Write `_meta/manifest.csv`: `relative_path,size_bytes,sha256,device,source_card,checked_at` (relative to the job folder, e.g. `01_raw/drone/DJI_0042.MP4`; device from exiftool Model if available; checked_at local `YYYY-MM-DD HH:MM`). Existing file: add only rows not in it yet, never change rows
5. Table: card files | copy 1 OK | copy 2a OK | missing | mismatched | expected sidecars missing
6. Verdict, exactly one:
   - **OK to format the card**: every card file in copy 1 AND copy 2a with the same hash
   - **DO NOT format**: what is missing/different + the fix (re-import those files, run again)
7. Append to `_system/backup-log.csv` (check = `ingest`, result = `OK` / `DO-NOT-FORMAT`)
8. Offer the next step: `check-content` on this job

## Never

- Never delete, format, move or rename anything on the card. In `01_raw` only the one-time photo rename of step 1.4, after OK
- Never say OK on size alone; the hash must match
