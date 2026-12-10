# Quality thresholds

Defaults are a starting point. **Calibrate once**: run `check-content` on ~10 shots I call sharp and ~10 I call soft, per camera, and set the numbers between the groups. Same for audio: one clean and one bad recording.

## Sharpness (ffmpeg `blurdetect`, HIGHER = SOFTER; measure at 1600 px wide)

| Source | GREEN | ORANGE (check by eye) | RED |
|---|---|---|---|
| photo preview | < {{7}} | {{7-10}} | > {{10}} |
| video (median of 1 frame/s) | < {{7}} | {{7-10}} | > {{10}} |
| party / low light / fast motion | < {{10}} | {{10-14}} | > {{14}} |

Tested on 1080p test footage: sharp 4.7, blurred 13.9. Calibrate on real footage. Edge-poor or deliberately dreamy shots (shallow focus, haze, sparklers): ORANGE at most, never RED on score alone.

## Exposure (ffmpeg `signalstats`, 8-bit luma)

- YAVG below {{40}} dark, above {{200}} bright, except: party/night (dark is normal) and log footage (flat by design; only check clipping)
- Clipping: more than {{2}}% of samples with YHIGH >= 250 (blown dress/sky) or YLOW <= 5

## Colour

- Per day part + camera: flag U or V more than {{4}} from the median (neutral ~128)
- Multicam: the same moment from two cameras should match; flag camera pairs whose medians differ more than {{6}}
- Golden hour, candles, party lights are warm/coloured on purpose: compare like with like

## Audio (vows and speeches are the critical ones)

- Clipped: `astats` Peak level >= {{-0.1}} dBFS AND Flat factor > {{10}} (tested: clean 3.6, clipped 31). 32-bit float recordings: check only the camera audio
- Too quiet: integrated loudness (`ebur128` I) below {{-35}} LUFS for a speech/vows recording
- Dropout: `silencedetect=noise=-50dB:d=1` inside ceremony/speeches = RED (tested: a 2 s gap found at exactly 3.0-5.0 s)
- No audio track on a ceremony/speeches camera that should have one = RED
- Wind/handling noise: flag by ear only (ORANGE "listen")

## Coverage (multicam)

- Per camera during ceremonie and speeches (times from the brief): a gap between one clip's end and the next clip's start longer than {{3}} s = ORANGE; longer than {{30}} s while no other camera covers it = RED
- Clips that stop at ~4 GB or ~29:59, or overheating stops: list them

## Integrity

- Hash differs from manifest.csv = RED; ffprobe can't open, or decode prints errors = RED; 0-byte = RED
- Slot 2 differs from slot 1 = ORANGE (tell me which files)
- Missing sidecar per gear.md = ORANGE

## Consistency (ORANGE unless noted)

- Frame rate not the house standard and not slow motion by intent
- Mixed resolution/codec/profile per camera within one day part
- Clocks more than {{2}} s apart between cameras/recorders (compare a shared moment, e.g. the kiss or a clap), more than {{2}} min = RED for the photo merge
