---
name: ingest
description: Bring memory cards (every camera, both slots, second shooter, audio recorders, drone) into the TB Visuals structure and verify them with SHA-256. Creates the job folder, writes _meta/manifest.csv and says per card whether it may be reused. Use after a wedding or shoot, or when the user says "ingest", "kaarten inladen", "may I format".
---

# Ingest

Claude does NOT copy the cards. The user imports into the job folder, with a second copy to copy 2a. Claude creates the folder, then verifies. A wedding cannot be reshot: be strict.

## 1. Job folder

1. Ask: date, couple/client, venue/address (skip if the job exists). Build the job_id with `_system/naming.md`
2. Not there yet: recreate the folders of `40_templates/job-template/` (no `.keep` files) in `10_jobs/YYYY/`, copy `05_admin/brief.md`, and create one subfolder per device that shot this job (`01_raw/video/fx3/`, `01_raw/foto/a7iv-2nd/`, `01_raw/audio/zoomf3/`...) using the codes in `_system/gear.md`
3. Tell the user what goes where: photos via Lightroom import with the rename template; video, audio, drone via Explorer/Finder (sidecars come along). Wait until they say the import is done
4. Photos not renamed at import? Offer the exiftool rename now (before Lightroom sees them): show old -> new, after OK run it identically on copy 1 and copy 2a, write `_undo_YYYY-MM-DD.csv`. Hashes don't change by renaming

## 2. Verify, card by card

Make a list of all cards first (device + slot), and tick them off; the user easily forgets one (second shooter, recorder, drone).
For each card ask the card ROOT (e.g. `F:\`, `/Volumes/Untitled`), not just DCIM: video often lives under `PRIVATE/`.

1. List all files recursively; ignore `.Trashes`, `System Volume Information`, `.DS_Store`, `.Spotlight-V100`
2. Match each card file to `01_raw/**` by name + size; renamed photos by hash. DNG conversion on import cannot be matched: advise the camera format
3. SHA-256 for card, copy 1 and copy 2a (Windows `Get-FileHash -Algorithm SHA256`, Mac `shasum -a 256`); progress every 50 files
4. Slot 2 cards (dual-slot backup): compare with slot 1 by name + hash; differences = list them (slot 2 may hold files slot 1 lost: import those)
5. Write `_meta/manifest.csv`: `relative_path,size_bytes,sha256,device,slot,source_card,checked_at` (relative to the job folder; checked_at local `YYYY-MM-DD HH:MM`). Existing: add only new rows
6. Table per card: files | copy 1 OK | copy 2a OK | missing | mismatched | sidecars missing
7. Verdict per card, exactly one:
   - **Verified (2 copies)**: every file in copy 1 AND 2a with the same hash. Card may be reused only after `backup-audit` confirms offsite for this job (wedding rule). Real estate: may be formatted now
   - **DO NOT format**: what is missing/different + the fix
8. Append to `_system/backup-log.csv` (check = `ingest`, result = `OK` / `DO-NOT-FORMAT`, notes = cards)
9. Next: `check-content` on this job

## Never

- Never delete, format, move or rename anything on a card. In `01_raw` only the one-time photo rename (step 1.4) after OK
- Never say OK on size alone
