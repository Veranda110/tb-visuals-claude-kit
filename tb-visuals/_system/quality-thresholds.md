# Quality thresholds

Defaults are a starting point. **Calibrate once** (README step): run `check-content` on 10 shots I call sharp and 10 I call soft, per camera, and set the numbers between the two groups.

## Sharpness (ffmpeg `blurdetect`, HIGHER = SOFTER)

Always measure on an image scaled to 1600 px wide, so scores compare across cameras.

| Source | GREEN | ORANGE (check by eye) | RED (soft) |
|---|---|---|---|
| photo preview | < {{7}} | {{7-10}} | > {{10}} |
| video (median of 1 frame/s) | < {{7}} | {{7-10}} | > {{10}} |
| FPV / fast motion | < {{10}} | {{10-14}} | > {{14}} |

Tested 2026-12-10 on 1080p test footage: sharp 4.7, blurred (gaussian sigma 4) 13.9. Real footage differs: calibrate.
Edge-poor scenes (white walls, sky, fog) give unreliable scores: mark ORANGE "check by eye", never RED on score alone.

## Exposure (ffmpeg `signalstats`, 8-bit luma 0-255)

- Average luma (YAVG) below {{40}} = dark, above {{200}} = bright
- Clipping: more than {{2}}% of frames with YHIGH >= 250 (highlights blown) or YLOW <= 5 (crushed)
- **Log footage (S-Log3, D-Log M, ...) looks flat and bright by design:** skip exposure flags, only check clipping
- **Bracketed photos:** judge the set (consecutive shots < {{2}} s apart with different exposure). Sharpness on the middle frame

## Colour consistency (ffmpeg `signalstats` UAVG / VAVG, neutral = ~128)

- Per room/scene within a job: flag a file whose U or V differs more than {{4}} from the median of that scene
- Example from the test: a warm cast moved U from 128.5 to 116.9
- Twilight and golden-hour shots are warm on purpose: compare them only with each other

## Integrity

- Hash differs from manifest.csv = RED (copy damaged or file changed)
- ffprobe can't open the file, or ffmpeg decode prints errors = RED
- 0-byte file, or a clip much shorter than its file size suggests = RED
- Missing sidecar that the gear table says should exist = ORANGE

## Consistency within a job (ORANGE unless noted)

- Frame rate differs from the house standard and is not slow motion by intent
- Mixed resolution, codec or bit depth for the same camera
- Mixed colour profiles (log and normal) for the same camera in one job
- Camera/drone clocks more than {{2}} min apart (compare first file times)
- Photos: mixed white-balance mode or picture profile within one room
