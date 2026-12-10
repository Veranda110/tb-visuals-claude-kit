---
name: check-content
description: Full integrity and quality check of a TB Visuals job - checksums, decode test, sharpness, exposure, colour, audio (clipping, dropouts, loudness), multicam coverage gaps during ceremony and speeches, clock sync, consistency - with a GREEN/ORANGE/RED report back to the user. Use after ingest, before editing, before archiving, or when asked "check this wedding", "is everything sharp", "is the audio OK", "klopt alles".
---

# Check content

Read first: `_system/quality-thresholds.md`, `_system/gear.md`, the job's `05_admin/brief.md` (timeline!) and `_meta/manifest.csv`.
Tools: `ffprobe`, `ffmpeg`, `exiftool`. Missing tool = "not checked", never "OK".
Modes: **quick** (default: new hashes + 10% random, open test, sampled quality, full audio checks on ceremony/speeches) or **full** (all hashes, full decode; run overnight). Estimate the time first (hashing ~1 min per 10 GB on SSD; full decode about real time or faster). A wedding is often 200-800 GB: say so.

## 1. Integrity (each original in 01_raw)

- Hash vs manifest (no manifest: create it, "baseline")
- Open: `ffprobe -v error -show_entries format=duration:format_tags=creation_time,timecode:stream=codec_type,codec_name,width,height,r_frame_rate,pix_fmt,color_transfer,sample_rate,channels -of json <file>`; photos `exiftool -validate -warning -a`
- Full mode: `ffmpeg -v error -i <file> -f null -` (any output = error)
- 0-byte, duplicates, missing sidecars per gear.md

## 2. Technical data -> `_meta/tech.csv`

`relative_path,type,device,start_time,duration_s,width,height,fps,codec,bit_depth,colour_profile,audio_channels,sample_rate,iso,shutter,aperture,focal_mm,wb_mode,day_part`
- start_time: photo DateTimeOriginal; video creation_time/timecode; audio file start (BWF/exif)
- day_part: from the brief's timeline by start_time

## 3. Picture quality -> `_meta/quality.csv`

`relative_path,blur_score,yavg,clip_pct,uavg,vavg,audio_peak_db,audio_flat,audio_lufs,silences,flags,verdict`
- Photos: preview via `exiftool -b -PreviewImage` (or `-JpgFromRaw`) to `_meta/previews/`, then `ffmpeg -i <preview> -vf "scale=1600:-1,blurdetect,signalstats,metadata=print:file=-" -f null -`. Weddings have thousands of photos: process in batches, report progress
- Video: 1 frame/s (max 120 samples): `ffmpeg -i <clip> -vf "fps=1,scale=1600:-1,blurdetect,signalstats,metadata=print:file=-" -an -f null -`; median blur, mean YAVG/UAVG/VAVG, clip_pct; plus `blackdetect` and `freezedetect`

## 4. Audio (all recorder files + camera audio of ceremony/speeches clips)

- Peak + clipping: `ffmpeg -i <f> -af astats -f null -` -> Overall "Peak level dB" and "Flat factor"
- Loudness: `ffmpeg -i <f> -af ebur128=peak=true -f null -` -> I (LUFS), Peak
- Dropouts: `ffmpeg -i <f> -af silencedetect=noise=-50dB:d=1 -f null -` -> silence_start/end (only a problem inside ceremony/speeches)
- No audio stream where gear.md says there should be one = RED

## 5. Coverage + clock sync -> `_meta/coverage.csv`

`device,file,start,end,duration_s,gap_before_s,day_part`
- Per device, sort clips by start time; gap = this start - previous end
- For ceremonie and speeches: list gaps over threshold and whether another camera or recorder covered them; clips ending near 4 GB / 29:59 / sudden stops
- Clock check: compare start times across devices around one shared moment (first clip after the ceremony start, or the kiss if find-moments ran); report offsets per device

## 6. Consistency

Per device and day part: frame rate vs house standard, resolution, codec, profile mix, WB-mode mix.

## 7. Report back

Write `_meta/report_YYYY-MM-DD.md` and `.html` (thumbnail per flagged file, coverage timeline per camera as a simple bar per device). Chat, max 10 lines:
1. Overall GREEN / ORANGE / RED + counts (GB, photos, clips, hours of video, audio files)
2. RED first: damaged files, audio clipping/dropouts in vows or speeches, coverage holes, then soft/dark
3. Clock offsets and consistency issues
4. What could not be checked
5. Next step (label-content, find-moments, color-assist)
Append to `_system/backup-log.csv` (check = `check-content`, result = overall).

## Never

- Never change, re-encode or repair originals
- Never RED on blur score alone for dreamy/low-light/edge-poor shots
