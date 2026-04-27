---
title: Signal Flow
parent: Reference
nav_order: 2
---

# Signal Flow

How everything connects — from source to your ears.

---

## Analogue Input Path

```
Instrument / Mic
     │
     ▼
[Preamp / Interface Input]   ← Gain knob here
     │
     ▼
[ADC — Analogue to Digital]
     │
     ▼
[DAW — Software]
     │
     ├──► [Recording track]
     │
     └──► [Monitor mix] → [DAC] → [Mixer] → [Speakers / Headphones]
```

## MIDI Path

```
MIDI Controller (USB)
     │
     ▼
[DAW — MIDI track]
     │
     ▼
[Software instrument / plugin]
     │
     ▼
[Audio output → Monitor mix]
```

## Full Session Signal Chain

| Source | Connection | Into | Out to |
|--------|-----------|------|--------|
| Vocal mic | XLR cable | Interface input 1 | DAW channel 1 |
| Acoustic guitar | ¼" jack | Interface input 2 | DAW channel 2 |
| Keys (audio out) | Stereo TRS | Interface inputs 3/4 | DAW channel 3 |
| MIDI controller | USB | DAW MIDI track | Software instrument |
| DAW master out | Interface playback | Mixer channels 1/2 | Speakers + headphones |

---

## Notes

- **Phantom power (48V):** supplies power through the XLR cable to condenser mics. Off for ribbons.
- **Direct monitoring:** hearing your input *directly* from the interface, bypassing the DAW, has near-zero latency — use this when tracking
- **DAW monitoring:** hearing your signal *through* the DAW introduces latency equal to your buffer size — only use for effects monitoring
