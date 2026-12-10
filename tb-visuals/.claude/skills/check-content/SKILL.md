---
name: check-content
description: Full quality and integrity check of a TB Visuals job or folder - checksums, decode test, sharpness, exposure, colour cast, frame rate/resolution/profile consistency, missing sidecars - and a clear report back to the user. Use after ingest, before editing, before archiving, or when the user asks "check this job", "is everything sharp", "klopt alles".
---

# Check content

Read first: `_system/quality-thresholds.md`, `_system/gear.md`, the job's `_meta/manifest.csv`.
Tools: `ffprobe`, `ffmpeg`, `exiftool`. Missing tool = that check is "not checked" in the report, never "OK".
Modes: **quick** (default: hashes for new files, open test, sampled quality) or **full** (every hash, full decode of every clip; slow, run overnight). Say how long it will take before starting (rough: hash ~1 min per 10 GB on SSD; full decode about real time or faster).

## 1. Integrity (per original in 01_raw)

- Hash vs `_meta/manifest.csv` (quick: files changed since last check + 10% random; full: all). No manifest: make it now and say "baseline, nothing to compare yet"
- Open test: `ffprobe -v error -show_entries format=duration:stream=codec_name,width,height,r_frame_rate,pix_fmt,color_transfer,color_primaries -of json <file>`; photos `exiftool -validate -warning -a <file>`
- Full mode decode: `ffmpeg -v error -i <file> -f null -` (any output line = error)
- 0-byte files, duplicates (same hash in two places), sidecars missing per `gear.md`

## 2. Technical data -> `_meta/tech.csv`

`relative_path,type,device,date_taken,duration_s,width,height,fps,codec,bit_depth,colour_profile,iso,shutter,aperture,focal_mm,wb_mode,exposure_comp,gps_present`
(ffprobe for video, `exiftool -csv` for photos and drone files; empty when unknown)

## 3. Quality -> `_meta/quality.csv`

`relative_path,blur_score,yavg,clip_pct,uavg,vavg,flags,verdict`

- Photos: extract the embedded preview (`exiftool -b -PreviewImage` or `-JpgFromRaw`, JPEG as is) to `_meta/previews/`, then
  `ffmpeg -i <preview> -vf "scale=1600:-1,blurdetect,signalstats,metadata=print:file=-" -f null -`
- Video: sample 1 frame/s (long clips: max 120 samples, spread evenly):
  `ffmpeg -i <clip> -vf "fps=1,scale=1600:-1,blurdetect,signalstats,metadata=print:file=-" -an -f null -`
  Use the median `lavfi.blur`, mean `YAVG/UAVG/VAVG`; clip_pct = % of samples with YHIGH >= 250 or YLOW <= 5. Also `blackdetect` and `freezedetect` for black/frozen stretches > 1 s
- Brackets: group as in quality-thresholds.md; score the set
- Apply the thresholds -> flags (`soft`, `dark`, `bright`, `clipped`, `cast`, `black-frames`, `frozen`, `edge-poor-check-by-eye`) and verdict GREEN / ORANGE / RED

## 4. Consistency (whole job)

Per device: frame rate vs house standard, resolution, codec, bit depth, colour profile mix, WB-mode mix per room, clock offset between devices. List each finding with the files involved.

## 5. Report back

Write `_meta/report_YYYY-MM-DD.md` and `_meta/report_YYYY-MM-DD.html` (the HTML shows a thumbnail per flagged file from previews/keyframes, red/orange/green per file). Then tell the user in chat, max 10 lines:

1. Overall: GREEN / ORANGE / RED + counts (files, GB, photos, clips, minutes)
2. RED first (damaged, soft, unusable), then ORANGE, each with file names
3. Consistency issues
4. What I could not check and why
5. Suggested next step (re-shoot list, `color-assist`, `label-content`)

Append to `_system/backup-log.csv` (check = `check-content`, result = overall).

## Never

- Never change, re-encode or "repair" originals. Only read
- Never call a file soft on the score alone when the scene is edge-poor: ORANGE, check by eye
