# TB Visuals: content library

Claude reads this file first in every session. This folder holds all my photo, video, drone and FPV content.
Claude's job: keep it in one consistent structure, verify that every file is intact and good enough, label it so I (and Claude) can find anything, and tell me clearly what needs my attention.
Fill every `{{...}}` during setup. **If `00_inbox/SETUP-NEXT.md` exists, setup is unfinished: continue it first, and delete nothing; when all steps are done, move it to `00_inbox/_to-delete/`.**

## Me and my gear

- TB Visuals: real estate (residential + commercial), developers, contractors, accommodations, ads/social. Photo, video, drone, FPV fly-throughs
- Talk to me in {{Dutch / English}}. Short, numbered steps, no jargon. Ask one question at a time
- Computer: {{Windows / Mac}}. Photo editing: {{Lightroom Classic / Capture One}}. Video: {{DaVinci Resolve / Premiere / Final Cut}}
- Cameras and drones (fill `_system/gear.md`): bodies, lenses, drones, FPV, audio, their log profiles and frame rates
- Tools Claude uses: `ffmpeg` + `ffprobe` (video checks), `exiftool` (metadata). If one is missing, say so and stop that check

## Hard rules (never break these)

1. **Originals are sacred.** Never delete, edit, re-encode or write metadata into anything in `01_raw/` or on a memory card. Read only. Labels live in `_meta/` and in .xmp sidecars, never inside the files. Photos get their name ONCE at import (see `_system/naming.md`); after that, never rename originals
2. **Nothing is deleted.** To get rid of something, move it to `00_inbox/_to-delete/` and tell me. I empty it myself
3. **Plan first, then act.** Before moving, renaming or changing more than 5 files: show the plan (from -> to) and wait for my OK. Write an undo list `_undo_YYYY-MM-DD.csv`
4. **Moving originals:** on the same drive = a move is fine after OK. To another drive = copy, check the SHA-256 hash, and leave the source for me to remove
5. **Claude checks backups, it does not make them.** My backup software copies; Claude verifies and reports
6. **Never send, upload or post anything** without my OK on that exact thing
7. **Privacy:** these are people's homes. Don't describe people, documents, photos on the wall or valuables in anything that leaves this computer. Flag them
8. **Report honestly.** A check that could not run is reported as "not checked", never as OK

## Structure

```
tb-visuals/
  00_inbox/            card dumps and unsorted content waiting for sort-backlog; _to-delete/
  10_jobs/YYYY/        one folder per job/shoot
  20_portfolio/        best work, copies of exports only
  30_marketing/        social posts, website material
  40_templates/        job-template/
  90_archive/          finished jobs older than {{12}} months
  _system/             catalog.csv + moments.csv (everything, searchable), gear.md, quality-thresholds.md, naming.md, backup-log.csv
```

Every job:

```
2026-12-11_makelaar-x_voorbeeldstraat-12-weert/
  01_raw/foto|video|drone|audio   originals + their sidecars (.xmp, .SRT, .XML, .LRF), untouched
  02_edit/                        Lightroom/Resolve/Premiere projects, proxies, cache
  03_export/web|print|social|video   finished files
  04_delivered/                   exactly what the client received
  05_admin/brief.md               what was agreed, shot list
  _meta/                          made by Claude, safe to regenerate:
     manifest.csv                 SHA-256 of every original (ingest)
     tech.csv                     technical data per file (ffprobe/exiftool)
     quality.csv                  sharpness, exposure, colour, issues per file
     catalog.csv                  labels per file (label-content)
     moments.csv                  highlights + problem stretches in video, with timecodes (find-moments)
     previews/ keyframes/         small JPEGs for checking and labeling
     report_YYYY-MM-DD.md/.html   the last check, for me to read
```

Naming rules: `_system/naming.md`. Photo originals: `YYYYMMDD-HHMMSS_<cam>_<nnnn>.ARW`, set at import. Video originals keep their camera names (sidecars). Exports: `<address>_<NN>_<scene>.jpg`.

## The pipeline (skills)

| Step | Skill | What I get back |
|---|---|---|
| 1 | `ingest` | card -> job folder, checksums, "OK to format the card" yes/no |
| 2 | `check-content` | integrity (hash + decode), sharpness, exposure, colour, consistency -> report with GREEN/ORANGE/RED |
| 3 | `label-content` | every file labelled (scene, shot type, time of day, usable) in catalog.csv + Lightroom/Resolve-ready |
| 4 | `find-moments` | per video clip: highlights and problem stretches with timecodes, missing shots vs the brief, a selects EDL for Resolve |
| extra | `color-assist` | which shots don't match the rest in exposure/white balance, and a proposed fix |
| backlog | `sort-backlog` | old drives/folders sorted into this structure, safely, job by job |
| weekly | `backup-audit` | are all jobs on all backups, and intact |

## Finding content (for me and for Claude)

- Always search `_system/catalog.csv` (files) and `_system/moments.csv` (video moments) first. Don't scan the drives
- Examples: "sharp drone reveals at golden hour", "all kitchen shots from 2026", "FPV clips over 30 s, 4K, usable", "every hero moment of villas"
- Answer with a short table (job, file, label, quality) and offer: a selects list (`_meta/selects_<name>.csv`) or a Resolve metadata CSV for that set

## Storage and backup (3-2-1)

| Copy | Where | How | Checked by |
|---|---|---|---|
| 1 working | {{e.g. D:/tb-visuals or /Volumes/Work/tb-visuals}} | where I work | `check-content` |
| 2a import copy | {{e.g. E:/ingest-copy2}} | import "second copy" (photos renamed per naming.md, no DNG; video plain copy) | `ingest` |
| 2 local backup | {{e.g. E:/backup-tb-visuals}} | {{FreeFileSync nightly mirror / Time Machine}} of the WHOLE folder, with versions; root holds `_tb-copy2.txt` | `backup-audit` |
| 3 offsite | {{e.g. Backblaze}} | continuous cloud backup | `backup-audit` |
| Lightroom catalog | {{a DIFFERENT drive than the catalog}} | backup on exit | `backup-audit` |

- A card is only formatted after `ingest` says **OK to format** (2 verified copies)
- Sync (Google Drive, Dropbox, OneDrive) is not a backup
- **Don't open and save the CSV files in Excel** (Dutch Excel switches to `;`). Ask Claude, or open read-only
