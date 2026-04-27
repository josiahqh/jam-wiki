---
title: Mix Templates
parent: Reference
nav_order: 3
---

# Mix Templates

DAW template documentation — load this at the start of each session to skip setup.

---

## Template: Standard Jam Session

**File:** `Jam_Session_Template.als` / `.logicx` / `.ptx` *(update with actual filename)*

### Channel Strip Layout

| Track # | Name | Input | Type | Key Plugins |
|---------|------|-------|------|-------------|
| 1 | Vocals | Interface 1 | Audio | Gate, EQ, light compression |
| 2 | Guitar | Interface 2 | Audio | EQ |
| 3–4 | Keys | Interface 3/4 | Audio Stereo | EQ |
| 5 | MIDI Keys | USB MIDI | Instrument | Software instrument of choice |
| 6 | Click | Internal | Audio | Metronome plugin |
| — | Master | — | Bus | Limiter (safety) |

### Standard Headphone Mix

Each player gets an aux send with their own balance. Current starting points:

| Player | Vocal | Guitar | Keys | Click |
|--------|-------|--------|------|-------|
| Vocals | 0 dB | -6 dB | -6 dB | -12 dB |
| Guitar | -6 dB | 0 dB | -6 dB | -6 dB |
| Keys | -6 dB | -6 dB | 0 dB | -6 dB |

Adjust to taste at the start of each session — these are just starting points.

---

## Notes

- Save a new session file for each session (don't overwrite the template)
- Naming convention: `YYYY-MM-DD_Jam.als`
- Archive sessions in `/Recordings/YYYY/`
