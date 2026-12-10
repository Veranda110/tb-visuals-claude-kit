---
name: find-moments
description: Find the key moments of a wedding (or shoot) across all cameras and audio with timecodes - entrance, vows, rings, kiss, speeches, laughter, first dance, plus problems like shake, soft, blocked view, unwanted guests - check them against the must-have list in the brief, and hand them to the editor as a selects EDL. Use after check-content, or when asked "find the moments", "highlights", "waar zit de kus", "selects".
---

# Find moments

Claude combines measurements (ffmpeg), contact sheets (frames in a grid) and, if available, transcripts. Fast and repeatable; the editor decides.

## 1. Measure (per video clip and audio file)

- Start timecode + fps: `ffprobe -v error -show_entries stream=r_frame_rate:stream_tags=timecode:format_tags=timecode,creation_time -of json <clip>` (no timecode = 00:00:00:00)
- Cuts: `ffmpeg -i <clip> -vf "scdet=threshold=10,metadata=print:file=-" -an -f null -` -> `lavfi.scd.time`
- Per second: motion (`signalstats` YDIF: ~0 static, steady = smooth move, spiky = shake), sharpness (`blurdetect`), exposure (YAVG): `ffmpeg -i <clip> -vf "fps=1,scale=960:-1,blurdetect,signalstats,metadata=print:file=-" -an -f null -`
- Audio energy: `ffmpeg -i <f> -af ebur128 -f null -` momentary loudness per 0.1 s; sudden rises = applause, cheering, laughter candidates
- Contact sheets into `_meta/keyframes/`: `ffmpeg -i <clip> -vf "fps=1/2,scale=480:-1,tile=4x2" <clip>_sheet_%02d.jpg` (8 frames, every 2 s; clips > 3 min every 4 s). Sheet N covers (N-1)*16 s to N*16 s, tiles left-to-right, top-to-bottom
- **Transcripts (optional, best for vows and speeches):** if this ffmpeg has the `whisper` filter and a model file is present (`_system/gear.md` names it), transcribe recorder files of ceremonie/speeches to `_meta/transcripts/<file>.srt`: `ffmpeg -i <f> -af "whisper=model=<model.bin>:language=nl:destination=_meta/transcripts/<file>.srt:format=srt" -f null -`. Not available: say so and use audio energy + sheets

## 2. Find moments

Use the brief's timeline to know where to look (ceremonie window, speeches window).
- Wedding highlights: `aankomst`, `intocht`, `vader-bruid`, `geloften`, `ringen`, `kus`, `uittocht`, `confetti`, `toost`, `speech-highlight` (laugh or emotional line, from transcript/audio), `reactie` (tears/laughter of couple or parents), `openingsdans`, `taart`, `sparklers`, `hero` (best 3-8 s of a clip), `drone-venue`, `detail`
- Real estate highlights: `reveal`, `establishing`, `orbit-best`, `fly-through`, `golden-light`, `detail-pass`, `hero`
- Problems: `shake`, `soft`, `exposure-jump`, `blocked` (guest/phone/officiant in front), `no-film-list`, `audio-clipped`, `audio-dropout`, `frozen`, `black`
- Same moment on several cameras: one row per camera, same `moment_id`, so the editor sees all angles; mark the best angle
- Refine edges with frames every 0.5 s around the boundary when it matters (`-ss <t-2> -t 4 -vf fps=2`)

## 3. Write

`_meta/moments.csv`:
`moment_id,device,clip,in_s,out_s,in_tc,out_tc,duration_s,moment,day_part,score_1_5,best_angle,audio_source,description,sharpness,motion,usable`
- tc = clip start timecode + seconds, `HH:MM:SS:FF` at the clip's fps
- audio_source: the recorder file + offset that covers this moment (for vows/speeches)
- Replace this job's rows in `_system/moments.csv` (same columns + `job_id` first)

**Must-have check**: every must-have moment in the brief found? List missing ones loudly (e.g. "ringen: only one angle, partly blocked").

## 4. Hand to the editor

- `_meta/selects_moments.edl` (CMX3600): one event per moment with score >= {{4}} (best angle first), source in/out = in_tc/out_tc, `* FROM CLIP NAME: <file>` under each event. Resolve: clips in the Media Pool, File > Import > Timeline > the EDL. First time: check it links; if not, use the CSV
- Optional, after OK: rough first-look cut `_meta/rough-cut_v01.mp4` (top moments in day order, 1080p proxy, no grade). Never a deliverable

## 5. Report back (max 10 lines)

Must-haves found/missing, top moments with best angle (thumbnails in the HTML report), audio problems in vows/speeches, problem stretches to avoid, usable minutes per day part.

## Never

- Never cut, trim or re-encode originals; outputs only in `_meta/`
- Transcripts stay local in `_meta/transcripts/`; never quote private speech content outside this computer
