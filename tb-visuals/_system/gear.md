# Gear

`check-content` uses this to know what "consistent" means. Fill during setup, update when gear changes.

| Code | Device | Role | Shoots in | Log/colour profile | Frame rates | Card layout (where files live) | Dual slot? | Sidecars |
|---|---|---|---|---|---|---|---|---|
| {{fx3}} | {{Sony FX3}} | {{A-cam ceremony}} | {{XAVC S-I 4K}} | {{S-Log3 / S-Cinetone}} | {{25 / 50 / 100}} | {{PRIVATE/M4ROOT/CLIP}} | {{yes, slot 2 = backup}} | {{.XML}} |
| {{a7iv}} | {{Sony A7 IV}} | {{photo + B-cam}} | {{ARW + XAVC}} | {{S-Cinetone}} | {{25 / 50}} | {{DCIM + PRIVATE/M4ROOT/CLIP}} | {{yes}} | {{.XML}} |
| {{a7iv-2nd}} | {{second shooter body}} | {{photo}} | {{ARW}} | | | {{DCIM}} | | |
| {{zoomf3}} | {{Zoom F3 / Tascam / DJI Mic}} | {{vows/speeches audio}} | {{WAV 32-bit float / 48 kHz}} | | | {{root or FOLDER01}} | | |
| {{mini4}} | {{DJI drone}} | {{venue/exterior}} | {{MP4 + DNG}} | {{D-Log M / Normal}} | {{25 / 50}} | {{DCIM/DJI_001}} | | {{.SRT, .LRF}} |

## House standards

- Project frame rate: {{25 fps}}; slow motion by intent: {{50 / 100}} (anything else is flagged)
- Resolution: {{3840x2160}}
- Audio: {{48 kHz}}, recorder level so speech peaks around {{-12 dBFS}}; 32-bit float recorders cannot clip in the file
- LUTs per log profile: {{S-Log3 -> ..., D-Log M -> ...}}
- **Clock sync:** all cameras, recorders and the second shooter set to the same time on the morning of every wedding (photo merge and multicam depend on it)
- Second shooter delivers: {{cards / drive / upload}}, same naming at import
- Whisper model for transcripts (optional, find-moments): {{path to a whisper.cpp ggml model, e.g. ggml-medium.bin, or "none"}}; check `ffmpeg -filters` lists `whisper`
