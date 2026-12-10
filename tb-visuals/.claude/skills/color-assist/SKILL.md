---
name: color-assist
description: Extra - find shots in a TB Visuals job that don't match the rest in exposure or white balance, check log-profile consistency, and propose corrections (Lightroom settings to sync, a correction per clip for video) with before/after previews. Never changes originals or edit projects. Use when the user asks about colour, white balance, "matcht dit", "kleurcorrectie", or after check-content flags casts.
---

# Color assist (extra)

Claude is a consistency assistant here, not a colourist. It finds outliers and proposes; the user grades.

## Do

1. Read `_meta/quality.csv` (YAVG, UAVG, VAVG) and `_meta/catalog.csv` (scene, time_of_day, device)
2. Group by scene + time_of_day + device. In each group, flag files whose exposure or U/V deviates beyond `_system/quality-thresholds.md`
3. Photos edited in Lightroom with XMP sidecars: read `crs:Temperature`, `crs:Tint`, `crs:Exposure2012`, `crs:Highlights2012`, `crs:Shadows2012` per photo (exiftool). Flag rooms where these vary a lot and name the best-matching "reference" photo. Advice in Lightroom words: "select 07-11, reference 09, Sync Settings: White Balance + Exposure"
4. Video: list per clip the colour profile (log or not) and check one LUT/transform per profile is used (e.g. S-Log3 -> Sony's conversion LUT, D-Log M -> DJI's LUT; the user names the LUT files in `_system/gear.md`). Propose per-clip offsets (exposure +/- stops estimate, warmer/cooler) for outliers
5. Optional preview: for max 6 outliers, make a side-by-side still in `_meta/color/` (original keyframe vs corrected) with ffmpeg (`eq` for brightness/contrast, `colorbalance` or `colortemperature` for warmth), so the user sees the proposal. Never apply to footage
6. Report: table per group (outliers, proposed fix, reference file) + max 3 actions

## Never

- Never change originals, exports, Lightroom catalogs or Resolve projects
- Never "fix" twilight/golden shots towards neutral; they are warm on purpose
