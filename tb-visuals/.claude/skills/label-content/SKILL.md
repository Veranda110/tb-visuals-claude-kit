---
name: label-content
description: Label every photo and clip of a TB Visuals job (scene/room, shot type, camera movement, time of day, subject, usable) into _meta/catalog.csv and the global _system/catalog.csv, so the user and Claude can find any shot later; exports keywords for Lightroom and a metadata CSV for DaVinci Resolve. Use after check-content, or when the user says "label", "benoemen", "tag this job", "make it searchable".
---

# Label content

Claude looks at small previews (photos) and keyframes (video) to label them. Tell the user once: previews of clients' homes are shown to Claude (training is off).

## 1. Prepare

- Photos: use `_meta/previews/` from check-content (make them if missing, 1024 px)
- Video: keyframes into `_meta/keyframes/`: first frame + 1 every 5 s, max 6 per clip, 640 px:
  `ffmpeg -i <clip> -vf "fps=1/5,scale=640:-1" -frames:v 6 _meta/keyframes/<clipname>_%02d.jpg`
- Read `_meta/tech.csv` and `_meta/quality.csv` so labels and quality sit in one row. For video, reuse the contact sheets of `find-moments` if they exist

## 2. Label -> `_meta/catalog.csv`

`job_id,relative_path,type,device,date_taken,duration_s,resolution,fps,scene_nl,scene_en,shot_type,movement,time_of_day,subject,keywords,quality,usable,privacy_flags,notes`

- scene: only words from `_system/naming.md`. Unsure = `check` + why in notes
- shot_type: `wide`, `medium`, `detail`, `aerial-high`, `aerial-low`, `fpv-flythrough`, `interior-walkthrough`, `exterior-establishing`, `twilight`, `people`, `b-roll`
- movement (video): `static`, `pan`, `tilt`, `push-in`, `pull-out`, `slide`, `orbit`, `reveal`, `top-down`, `fly-through`, `handheld`, `timelapse`, `hyperlapse`
- time_of_day: `day`, `golden`, `blue-hour`, `night`, `overcast`
- subject: short, e.g. `keuken met kookeiland`, `voorgevel met oprit`, `zwembad villa`
- keywords: 5-10, in the delivery language(s)
- quality: the verdict from quality.csv; usable: `yes` / `check` / `no` (no = RED in quality, or obviously a test/mis-fire)
- privacy_flags: `person`, `face-in-photo-frame`, `document-or-screen`, `licence-plate`, `house-number-other-home`, `valuables`, `photographer-reflection`

Show the user a summary first: counts per scene and shot type, all `check` and privacy items. Corrections from the user win; remember them in notes.

## 3. Publish the labels

1. Append/replace this job's rows in `_system/catalog.csv` (global index; same columns; replace = all rows of this job_id, never other jobs)
2. **Lightroom (photos):** write keywords into the XMP sidecars only, never into RAW files: `exiftool -o %d%f.xmp` style or edit the existing `.xmp` next to the RAW, with `-overwrite_original` on the .xmp only. Then tell the user: Lightroom > select all > Metadata > Read Metadata from Files. For JPEG-only originals: do not write; give the keyword list instead
3. **DaVinci Resolve (video):** write `_meta/resolve-metadata.csv` with columns `File Name,Keywords,Description,Scene,Shot,Comments` (File Name = exact clip file name). In Resolve: Media Pool > select clips > File > Import Metadata To > Media Pool, match by file name. First time: export a CSV from Resolve and check the header names match; adjust here if not
4. Premiere / Final Cut: give the same CSV and say metadata import differs per app; don't write into the clips

## Never

- Never write metadata into originals in `01_raw` (sidecar .xmp is OK, after the user's OK)
- Never describe flagged privacy items in detail
- Never mark something `usable=no` because of taste; only for technical or obvious reasons. Selects are the user's call
