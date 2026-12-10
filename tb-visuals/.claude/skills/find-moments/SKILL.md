---
name: find-moments
description: Scan the video clips of a TB Visuals job (camera, drone, FPV) for highlights and problem moments with timecodes - reveals, best orbit, fly-through, golden light, hero shots, plus shake, soft, obstructions, unwanted people - check them against the shot list, and hand them to the editor as a selects EDL. Use after check-content, or when the user asks "find the best moments", "highlights", "wat zijn de beste shots", "selects".
---

# Find moments

Claude reads measurements (ffmpeg) plus contact sheets (small frames in a grid) instead of watching every frame: fast and repeatable.

## 1. Measure (per clip in `01_raw/video` and `01_raw/drone`)

- Start timecode + fps: `ffprobe -v error -show_entries stream=r_frame_rate:stream_tags=timecode:format_tags=timecode -of json <clip>` (no timecode = 00:00:00:00)
- Cuts (for multi-shot clips): `ffmpeg -i <clip> -vf "scdet=threshold=10,metadata=print:file=-" -an -f null -` -> `lavfi.scd.time` = cut at that second
- Per second: motion `signalstats` YDIF (frame difference: ~0 static, steady = smooth move, spiky = shake/jerk), sharpness `blurdetect` and exposure YAVG (reuse `_meta/quality.csv` sampling where possible):
  `ffmpeg -i <clip> -vf "fps=1,scale=960:-1,blurdetect,signalstats,metadata=print:file=-" -an -f null -`
- Contact sheets into `_meta/keyframes/`: 8 frames per sheet, one every 2 s (clips > 3 min: every 4 s), no text overlay:
  `ffmpeg -i <clip> -vf "fps=1/2,scale=480:-1,tile=4x2" <clip>_sheet_%02d.jpg`
  Sheet N covers seconds (N-1)*16 to N*16; tile order left-to-right, top-to-bottom = +2 s each

## 2. Find moments

Look at the sheets together with the numbers. Moment types:

- Highlights: `hero` (best 3-8 s of the clip), `reveal` (building/view appears), `establishing`, `orbit-best`, `fly-through` (door/window pass), `top-down`, `golden-light`, `sun-flare`, `detail-pass`, `transition` (natural wipe: passing a wall/tree, whip), `people-action` (ads)
- Problems: `shake`, `soft`, `exposure-jump`, `obstruction` (prop/leg/branch in frame), `unwanted-person`, `privacy` (documents, faces in photos, plates), `frozen`, `black`

Refine edges: when a boundary matters, pull extra frames every 0.5 s around it (`-ss <t-2> -t 4 -vf fps=2`). Moments shorter than 2 s only if `hero` or `transition`.

## 3. Write

`_meta/moments.csv`:
`clip,in_s,out_s,in_tc,out_tc,duration_s,moment,scene,score_1_5,description,sharpness,motion,usable`
- tc = clip start timecode + seconds, `HH:MM:SS:FF` at the clip's fps
- Append this job's rows to `_system/moments.csv` (same columns + `job_id` first; replace earlier rows of this job only)

Shot list check: compare with `05_admin/brief.md`. List shots that were asked but not found (e.g. "no drone of the rear facade").

## 4. Hand to the editor

- `_meta/selects_moments.edl`: CMX3600 EDL, one event per moment with score >= {{4}} (or what the user picks), source in/out = in_tc/out_tc, `* FROM CLIP NAME: <file name>` under each event. In Resolve: clips in the Media Pool, then File > Import > Timeline > the EDL = a selects timeline. First time: check that it links; if not, fall back to the CSV
- Optional, after OK: rough first-look cut `_meta/rough-cut_v01.mp4` (top moments in shot-list order, 1080p proxy quality, no grading) to judge coverage. Never a deliverable

## 5. Report back (max 10 lines)

Top 5 moments per clip type (with sheet thumbnail in the HTML report), shots missing vs the brief, problem stretches to avoid, total usable minutes.

## Never

- Never cut, trim or re-encode originals. Only read; outputs go to `_meta/`
- Score on usefulness for real-estate/ads editing, not on taste alone; the user decides the final selects
