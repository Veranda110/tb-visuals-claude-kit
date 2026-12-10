# Naming rules

One rule set, used by me and by Claude. Change it here, nowhere else.

## Basics

- lowercase (except camera extensions like `.ARW`), no spaces, no accents (`é` -> `e`), only `_` and `-` as separators
- `_` separates parts, `-` joins words inside a part
- Dates ISO and sortable: folders `YYYY-MM-DD`, file timestamps `YYYYMMDD-HHMMSS`
- Versions: `_v01`, `_v02` (never "final", "final2", "definitief-echt")

## Job folder

`YYYY-MM-DD_<client-slug>_<address-or-project-slug>` inside `10_jobs/YYYY/`

- `2026-12-11_makelaar-x_voorbeeldstraat-12-weert`
- `2026-12-14_hotel-y_rooftop-campaign`
- Client slug: short and stable, the same for every job of that client
- address-slug = the 3rd part of the job_id

## Photo originals: renamed ONCE, at import

`YYYYMMDD-HHMMSS_<cam>_<nnnn>.<ext>`

- `20261211-143205_a7iv_1234.ARW` (+ `20261211-143205_a7iv_1234.xmp`)
- `20261211-151010_mini4_0042.DNG`
- `YYYYMMDD-HHMMSS` = capture time: camera and drone shots sort together in shooting order, brackets stay next to each other
- `<cam>` = short device code from `_system/gear.md` (`a7iv`, `r5`, `mini4`, `air3`, `fpv`)
- `<nnnn>` = the camera's own file counter: unique together with the time, and traceable back to the card
- No job or room in the original name: the folder says the job, the catalog says the room. Names stay valid if a file moves
- **Who renames:** the import tool (Lightroom import "File Renaming" with a template: capture date + time tokens, custom text for the device code, original number suffix; check the exact token names in the template editor) or `exiftool` during `ingest` after OK. Never after the files are in a Lightroom catalog: then only via Lightroom's Library > Rename Photos, or links break
- Lightroom's own suffixes on merges/edits stay as they are (`-HDR`, `-Pano`, `-Edit`)

## Video originals: keep the camera name

`C0001.MP4`, `DJI_20261211151010_0001_D.MP4` stay as they are, because sidecars pair by name (Sony `C0001M01.XML`, DJI `.SRT`/`.LRF`) and editors relink by name. Labels and moments live in `_meta/catalog.csv` and `_meta/moments.csv`.
Import video with Explorer/Finder or the camera's own tool, not Lightroom (Lightroom does not bring the sidecars).

## Exports (03_export): the client-facing names

`<address-slug>_<NN>_<scene>[_<variant>].<ext>`

- `voorbeeldstraat-12-weert_01_voorgevel.jpg`
- `voorbeeldstraat-12-weert_07_keuken_close.jpg`
- `voorbeeldstraat-12-weert_12_woonkamer_staged.jpg` (virtually staged: ALWAYS `_staged`)
- NN = presentation order: voorgevel, other facades, entree/hal, woonkamer, keuken, eethoek, slaapkamers, badkamers, other rooms, tuin/terras, drone, detail
- Variants: `_close` (close-up of the same scene), `_staged`, `_twilight`, `_v02`
- Development / construction series add the visit: `<project-slug>_visit-03_<NN>_<scene>.jpg`
- Video: `<address-slug>_<type>_<ratio>_v01.mp4`: `voorbeeldstraat-12-weert_tour_16x9_v01.mp4`, `..._reel_9x16_v01.mp4`, `..._fpv_16x9_v01.mp4`

## Scene words (pick one, NL by default; `label-content` and `find-moments` use this list)

voorgevel, achtergevel, zijgevel, tuin, terras, balkon, dakterras, entree, hal, overloop, woonkamer, keuken, eethoek, werkkamer, slaapkamer, kinderkamer, badkamer, toilet, bijkeuken, berging, zolder, kelder, garage, carport, oprit, drone-overzicht, drone-omgeving, detail, uitzicht, kantoor, vergaderruimte, werkplaats, bedrijfshal, receptie, kantine, buitenterrein

English twin (for EN deliveries): front, rear, side, garden, terrace, balcony, roof-terrace, entrance, hall, landing, living-room, kitchen, dining, study, bedroom, kids-room, bathroom, toilet, utility, storage, attic, basement, garage, carport, driveway, drone-overview, drone-area, detail, view, office, meeting-room, workshop, warehouse, reception, canteen, grounds
