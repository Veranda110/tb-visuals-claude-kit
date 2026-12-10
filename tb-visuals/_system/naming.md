# Naming rules

One rule set, used by me and by Claude. Change it here, nowhere else.

## Basics

- lowercase (except camera extensions like `.ARW`), no spaces, no accents (`é` -> `e`), only `_` and `-`
- `_` separates parts, `-` joins words inside a part
- Dates: folders `YYYY-MM-DD`, file timestamps `YYYYMMDD-HHMMSS`
- Versions: `_v01`, `_v02` (never "final", "final2")

## Job folder

`YYYY-MM-DD_<who>_<where>` inside `10_jobs/YYYY/`

- Wedding: `2027-06-12_anna-tom_kasteel-x` (first names of the couple, venue)
- Real estate: `2027-03-04_makelaar-x_voorbeeldstraat-12-weert`
- Commercial: `2027-03-20_hotel-y_rooftop-campaign`

## Device codes (folders and photo names)

Short, fixed, from `_system/gear.md`: `fx3`, `a7iv`, `a7iv-2nd` (second shooter), `zoomf3`, `djimic`, `mini4`, `fpv`. Same camera = same code forever.

## Photo originals: renamed ONCE, at import

`YYYYMMDD-HHMMSS_<cam>_<nnnn>.<ext>`, e.g. `20270612-143205_a7iv_1234.ARW`

- Capture time first: main and second shooter merge into one timeline (so their clocks must match, see gear.md)
- `<nnnn>` = the camera's own counter: unique with the time, traceable to the card
- No couple or moment in the original name: the folder says the job, the catalog says the moment
- Who renames: the import tool (Lightroom import "File Renaming" template: capture date/time tokens, custom text for the device code, original number suffix; check exact token names in the app) or exiftool during `ingest` after OK. Never after files are in a Lightroom catalog (then only Library > Rename Photos)
- Lightroom suffixes stay (`-HDR`, `-Pano`, `-Edit`)

## Video and audio originals: keep the camera name

`C0001.MP4`, `ZOOM0004.WAV`, `DJI_..._D.MP4` stay as they are: sidecars pair by name, editors relink by name. The camera is known from its folder (`01_raw/video/fx3/`). Labels and moments live in `_meta/`.
Import video/audio with Explorer/Finder or the camera's tool, not Lightroom (Lightroom drops sidecars).

## Exports (03_export)

Wedding:
- Gallery: `<who>_<NNNN>_<daypart>.jpg`, NNNN in time order: `anna-tom_0412_ceremonie.jpg`
- Films: `<who>_<type>_<ratio>_v01.mp4`: `anna-tom_highlight_16x9_v01.mp4`, `anna-tom_ceremony-full_16x9_v01.mp4`, `anna-tom_speeches_16x9_v01.mp4`, `anna-tom_teaser_9x16_v01.mp4`

Real estate / commercial:
- `<address>_<NN>_<scene>[_variant].jpg`: `voorbeeldstraat-12-weert_01_voorgevel.jpg`; variants `_close`, `_staged` (virtually staged: ALWAYS), `_twilight`
- Video: `<address>_tour_16x9_v01.mp4`, `<address>_reel_9x16_v01.mp4`

## Wedding words (day parts and moments; used by label-content and find-moments)

Day parts: voorbereiding, first-look, ceremonie, receptie, groepsfoto, shoot, diner, speeches, openingsdans, feest, details, venue
Moments: aankomst, intocht, vader-bruid, geloften, ringen, kus, uittocht, confetti, felicitaties, toost, speech, lach, traan, openingsdans, taart, boeket, sparklers, exit
People (roles only, never names): koppel, bruid, bruidegom, partner, ouders, getuigen, bruidsgezelschap, gast, kind, ambtenaar, spreker
EN twin: getting-ready, first-look, ceremony, reception, group-photos, couple-shoot, dinner, speeches, first-dance, party, details, venue / arrival, entrance, father-of-bride, vows, rings, kiss, recessional, confetti, congratulations, toast, speech, laugh, tears, first-dance, cake, bouquet, sparklers, exit

## Real estate scene words

voorgevel, achtergevel, zijgevel, tuin, terras, balkon, dakterras, entree, hal, overloop, woonkamer, keuken, eethoek, werkkamer, slaapkamer, kinderkamer, badkamer, toilet, bijkeuken, berging, zolder, kelder, garage, carport, oprit, drone-overzicht, drone-omgeving, detail, uitzicht, kantoor, vergaderruimte, werkplaats, bedrijfshal, receptie-bedrijf, kantine, buitenterrein
