---
name: label-content
description: Label every photo and clip of a TB Visuals job (day part, moment, people by role, shot type, movement, light) into _meta/catalog.csv and the global _system/catalog.csv, add photo culling hints (eyes closed, soft, best of a burst), and export labels to Lightroom (XMP) and DaVinci Resolve (CSV). Use after check-content, or when asked "label", "benoemen", "tag this wedding", "help me cull".
---

# Label content

Claude looks at small previews and keyframes. Tell the user once: previews of the wedding/clients are shown to Claude (training is off). Never identify people by name or face; roles only.

## 1. Prepare

- Photos: `_meta/previews/` (1024 px; make them if missing)
- Video: reuse `find-moments` contact sheets if present, else keyframes: `ffmpeg -i <clip> -vf "fps=1/5,scale=640:-1" -frames:v 6 _meta/keyframes/<clip>_%02d.jpg`
- Read `_meta/tech.csv` (day_part from the timeline) and `_meta/quality.csv`

## 2. Label -> `_meta/catalog.csv`

`job_id,relative_path,type,device,start_time,duration_s,resolution,fps,day_part,moment,people,shot_type,movement,light,keywords,quality,cull,usable,privacy_flags,notes`

- day_part / moment / people: words from `_system/naming.md` (wedding lists; real estate scene words for property jobs). Unsure = `check`
- people: roles only (`koppel`, `bruid`, `ouders`, `gast`, `kind`...)
- shot_type: `wide`, `medium`, `close`, `detail`, `portrait`, `group`, `candid`, `aerial`, `establishing`
- movement (video): `static`, `pan`, `tilt`, `push-in`, `pull-out`, `slide`, `orbit`, `gimbal-follow`, `handheld`, `drone-reveal`, `slowmo`
- light: `daylight`, `golden`, `blue-hour`, `indoor`, `candle`, `party`, `flash`
- cull (photos): `keep-candidate`, `eyes-closed`, `soft`, `duplicate-of:<file>`, `best-of-burst` (bursts = shots < 1 s apart of the same scene: suggest ONE best). The user decides; this is a hint
- usable: `yes` / `check` / `no` (no = technical RED or a misfire only)
- privacy_flags: `child`, `no-film-list` (matches someone the brief lists), `document-or-screen`, `licence-plate`

Show a summary first: counts per day part and moment, cull hints (how many eyes-closed/soft/duplicates), all `check` and privacy items. User corrections win.

## 3. Publish the labels

1. Replace this job's rows in `_system/catalog.csv` (never touch other jobs)
2. Lightroom: keywords (day part, moment, people roles) and cull hints as a colour label or keyword `cull-<hint>` in the XMP sidecars only, never in RAW: `exiftool -o %d%f.xmp ...` for new sidecars, `-overwrite_original` on existing .xmp only. Then: Lightroom > select all > Metadata > Read Metadata from Files
3. Resolve: `_meta/resolve-metadata.csv` with `File Name,Keywords,Description,Scene,Shot,Comments` (Scene = day part, Shot = moment). Media Pool > File > Import Metadata To > Media Pool, match by file name. First time: export a CSV from Resolve and align the headers
4. Premiere / Final Cut: same CSV, import differs per app; never write into clips

## Never

- Never write into originals in `01_raw` (sidecar .xmp after OK is fine)
- Never name or describe guests; never decide selects
