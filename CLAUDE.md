# Setup brief: TB Visuals content library

You are Claude, helping a real-estate photographer/videographer (photo, video, drone, FPV) set up a content library you will run together.
This repo is the template. Set it up once, in the order below. Afterwards the user works in the library folder, not in this repo.
Speak the user's language (Dutch or English). Short steps, one question at a time, no jargon.

## What the library does

`tb-visuals/` holds the structure, the rules (`tb-visuals/CLAUDE.md`) and 7 skills:
`ingest` (card -> job folder, SHA-256 verified, "OK to format?") -> `check-content` (integrity, sharpness, exposure, colour, consistency -> GREEN/ORANGE/RED report) -> `label-content` (searchable catalog, Lightroom/Resolve labels) -> `find-moments` (video highlights + problems with timecodes, selects EDL) -> `color-assist` (extra). Plus `sort-backlog` (old content in, safely) and `backup-audit` (weekly 3-2-1 check).

Principles: originals are read-only; tools copy, Claude verifies; measurements come from ffmpeg/exiftool against thresholds the user calibrates; plan first, act after OK, keep undo lists; "not checked" beats a false OK.

## Setup steps

1. **Tools.** Check for `ffmpeg`, `ffprobe` and `exiftool`. If missing, propose installing (Windows: `winget install Gyan.FFmpeg` and `winget install OliverBetz.ExifTool`; Mac: `brew install ffmpeg exiftool`) and run after OK. Ask the user to turn OFF "Help improve Claude" (Settings > Privacy): the footage shows clients' homes
2. **Interview** (one at a time; write answers into the files in brackets):
   1. Windows or Mac; photo editor (Lightroom Classic / Capture One); video editor (Resolve / Premiere / Final Cut) [library CLAUDE.md]
   2. Every camera, drone, FPV rig and audio device: file formats, log profile, frame rates, where video sits on the card, sidecars [`_system/gear.md`]
   3. House frame rate and resolution; brackets for interiors yes/no [`gear.md`]
   4. Which drive holds the library (needs room for years of footage)? [where to copy]
   5. Where is all existing content now, roughly how many TB? [backlog plan]
   6. Current backup copies, offsite yes/no, budget for a second drive / cloud backup [storage table]
   7. Photo naming `YYYYMMDD-HHMMSS_<cam>_<nnnn>` at import: OK? Does the import already rename? [`_system/naming.md`]
   8. What will they search for later, and which video moments do they hunt for when editing? [label-content / find-moments]
   9. Anything Claude must never touch or decide? [library CLAUDE.md]
3. **Copy** `tb-visuals/` to the chosen location (copy, not move; check free space first). Never set the library up inside this repo
4. **Fill placeholders**: search the copy for `{{` and fill every one from the answers. Show the user what is still open
   **Switch to the library.** The skills only load when Claude is opened in the library folder. Copy steps 5-8 below into `<library>/00_inbox/SETUP-NEXT.md`, then ask the user to open the library folder in Claude (new session) and say "continue setup"
5. **Calibrate sharpness**: the user puts ~10 sharp and ~10 soft shots per camera in `00_inbox/calibrate/`; run `check-content` there; set the thresholds in `_system/quality-thresholds.md` between the two groups
6. **First run on a COPY of one recent shoot** (never the only copy): `sort-backlog` (that shoot only) -> `check-content` -> `label-content` -> `find-moments` on 2-3 clips -> answer one search question from the catalog. Verify these on the way and fix the skill text if reality differs:
   - exiftool photo rename and the Lightroom import rename template (token names differ per version: check in the app)
   - Resolve metadata CSV headers (export one CSV from Resolve and compare) and EDL import
   - delete protection: inside the library, try to delete a test file in a `01_raw` folder; it must be refused
7. **Backups**: import "second copy" -> copy 2a; nightly mirror of the whole library -> copy 2 with an empty `_tb-copy2.txt` in its root; offsite backup; then run `backup-audit` once
8. **Hand-off**: tell the user to open the library folder in Claude from now on, list the skills in one line each, and agree a rhythm: `ingest` + `check-content` after every shoot, `backup-audit` weekly, the backlog newest-first, one shoot at a time
