# TB Visuals: content library

Claude reads this file first in every session. This folder holds all my content: mainly **weddings (video first, then photo)**, plus real estate and commercial work on the side.
Claude's job: keep everything in one consistent structure, verify every file is intact and good enough, label it so I (and Claude) can find any moment, and tell me clearly what needs my attention.
Fill every `{{...}}` during setup. **If `00_inbox/SETUP-NEXT.md` exists, setup is unfinished: continue it first, and delete nothing; when all steps are done, move it to `00_inbox/_to-delete/`.**

## Me and my gear

- TB Visuals: wedding films + photography; real estate, commercial and FPV on the side
- Talk to me in {{Dutch / English}}. Short, numbered steps, no jargon. Ask one question at a time
- Computer: {{Windows / Mac}}. Photo: {{Lightroom Classic / Capture One}}. Video: {{DaVinci Resolve / Premiere / Final Cut}}
- Cameras, audio recorders, drones, second shooters: `_system/gear.md`
- Tools Claude uses: `ffmpeg` + `ffprobe` (video/audio checks), `exiftool` (metadata). Missing = say so, that check is "not checked"

## Hard rules (never break these)

1. **Originals are sacred.** Never delete, edit, re-encode or write metadata into anything in `01_raw/` or on a memory card. Read only. Labels live in `_meta/` and .xmp sidecars. Photos get their name ONCE at import (`_system/naming.md`); after that, never rename originals
2. **A wedding cannot be reshot.** Cards are not reused until the job is on copy 1, copy 2 AND offsite, all verified. When in doubt: keep the card
3. **Nothing is deleted.** To get rid of something, move it to `00_inbox/_to-delete/` and tell me. I empty it myself
4. **Plan first, then act.** Before moving, renaming or changing more than 5 files: show the plan (from -> to), wait for my OK, write `_undo_YYYY-MM-DD.csv`
5. **Moving originals:** same drive = move after OK. Other drive = copy, compare SHA-256, leave the source for me
6. **Claude checks backups, it does not make them.** My backup software copies; Claude verifies and reports
7. **Never send, upload or post anything** (galleries, films, socials) without my OK on that exact thing
8. **Privacy.** Guests and children did not sign anything. Never identify guests by name or face, only by role (couple, parents, wedding party, guest, child). Respect the no-film/no-photo list in the brief. Don't describe people or private items in anything that leaves this computer
9. **Report honestly.** A check that could not run is "not checked", never OK

## Structure

```
tb-visuals/
  00_inbox/            card dumps and unsorted content; _to-delete/
  10_jobs/YYYY/        one folder per wedding / job
  20_portfolio/        best work (only with publication consent, see brief)
  30_marketing/        socials, website
  40_templates/        job-template/
  90_archive/          delivered jobs older than {{12}} months
  _system/             catalog.csv + moments.csv (searchable), gear.md, quality-thresholds.md, naming.md, backup-log.csv
```

Every job:

```
2027-06-12_anna-tom_kasteel-x/
  01_raw/video/<cam>/        one folder per camera (cam codes from gear.md), originals + sidecars
  01_raw/foto/<cam>/         per photo body (incl. second shooter)
  01_raw/audio/<recorder>/   lav/recorder files (vows, speeches)
  01_raw/drone/
  02_edit/                   Resolve/Premiere/Lightroom projects, proxies, cache
  03_export/film|gallery|social|web   finished files
  04_delivered/              exactly what the couple/client received
  05_admin/brief.md          timeline of the day, must-have moments, no-film list, deliverables
  _meta/                     made by Claude, safe to regenerate: manifest.csv, tech.csv, quality.csv,
                             coverage.csv, catalog.csv, moments.csv, transcripts/, previews/, keyframes/, report_*.md/.html
```

Naming: `_system/naming.md`. Photo originals `YYYYMMDD-HHMMSS_<cam>_<nnnn>.ARW` (set at import); video keeps camera names.

## The pipeline (skills)

| Step | Skill | What I get back |
|---|---|---|
| 1 | `ingest` | cards (both slots, every camera/recorder) -> job folder, checksums, "card may be reused" yes/no |
| 2 | `check-content` | integrity, sharpness, exposure, colour, **audio** (clipping, dropouts, levels), **coverage gaps** per camera, clock sync -> GREEN/ORANGE/RED report |
| 3 | `label-content` | every file labelled (day part, moment, people by role, shot type) + photo culling hints (eyes closed, soft, bursts) |
| 4 | `find-moments` | key moments with timecodes (entrance, vows, rings, kiss, speeches, first dance...), missing must-haves, selects EDL |
| extra | `color-assist` | cameras and shots that don't match, proposed fix |
| backlog | `sort-backlog` | old content sorted in, safely, job by job |
| weekly | `backup-audit` | every job on every backup, intact; offsite confirmed |

## Finding content

- Search `_system/catalog.csv` (files) and `_system/moments.csv` (moments) first. Don't scan the drives
- Examples: "all ring exchanges from 2026 with clean audio", "first dances shot on the gimbal", "sunset couple shots, sharp", "speeches with laughter"
- Answer with a short table and offer a selects list or a Resolve EDL/CSV

## Storage and backup (3-2-1, stricter for weddings)

| Copy | Where | How | Checked by |
|---|---|---|---|
| 1 working | {{e.g. D:/tb-visuals}} | where I work | `check-content` |
| 2a import copy | {{e.g. E:/ingest-copy2}} | import "second copy" (photos renamed per naming.md; video plain copy) | `ingest` |
| 2 local backup | {{e.g. E:/backup-tb-visuals}} | {{FreeFileSync nightly mirror / Time Machine}} of the WHOLE folder, with versions; root holds `_tb-copy2.txt` | `backup-audit` |
| 3 offsite | {{e.g. Backblaze}} | continuous cloud backup | `backup-audit` |
| Catalog/projects | {{a DIFFERENT drive}} | Lightroom backup on exit; Resolve project backups on | `backup-audit` |

- Dual-slot cameras: slot 2 is a backup, not a copy 2. Import slot 1, verify slot 2 matches
- Sync (Google Drive, Dropbox, OneDrive) is not a backup
- **Don't open and save the CSV files in Excel** (Dutch Excel switches to `;`). Ask Claude, or open read-only
