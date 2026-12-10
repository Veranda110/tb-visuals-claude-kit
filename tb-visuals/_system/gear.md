# Gear

`check-content` uses this to know what "consistent" means. Fill during setup, update when gear changes.

| Device | Type | Shoots in | Log/colour profile | Frame rates used | Card layout (where video lives) | Sidecars |
|---|---|---|---|---|---|---|
| {{e.g. Sony A7 IV}} | camera | {{ARW + XAVC S-I 4K}} | {{S-Log3 / S-Cinetone}} | {{25 / 50}} | {{DCIM (photo), PRIVATE/M4ROOT/CLIP (video)}} | {{.XML per clip}} |
| {{e.g. DJI Mini 4 Pro / Air 3}} | drone | {{DNG + MP4}} | {{D-Log M / Normal}} | {{25 / 30 / 60}} | {{DCIM/DJI_001}} | {{.SRT, .LRF}} |
| {{e.g. FPV quad + action cam}} | fpv | {{MP4}} | {{flat / normal}} | {{50 / 60}} | {{DCIM}} | {{gyro data?}} |

## House standards

- Project frame rate: {{25 fps}} (everything else is flagged unless it is slow motion by intent, e.g. 50/100 for 2x/4x)
- Resolution: {{3840x2160}} video, photos {{full res}}
- White balance: {{fixed per room / auto}}; photos bracketed: {{yes, 3/5 frames}} (brackets are judged as a set, not per frame)
- Clock sync: camera and drone clocks set to the same time ({{checked monthly}})
