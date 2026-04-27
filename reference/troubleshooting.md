---
title: Troubleshooting
parent: Reference
nav_order: 4
---

# Troubleshooting

Common problems we've already solved. Add a new section when you fix something new.

---

## No Sound at All

**Check first:**
- Is the interface powered on and recognised by the OS? (Check System Preferences → Sound)
- Is the correct interface selected in DAW preferences?
- Are monitors or headphones plugged in and at non-zero volume?
- Is the DAW output channel muted?

---

## Latency / Audio is Delayed

**Cause:** Buffer size too large.

**Fix:** Lower buffer size in DAW audio preferences to 128 samples. Don't go lower than 64 unless your machine handles it without glitching.

**Note:** If CPU is spiking with 128, close unused plugins before reducing the buffer further.

---

## MIDI Dropout / Keys Stop Responding

**Cause (99% of cases):** USB hub contention — interface and MIDI controller sharing a hub.

**Fix:** Plug both the interface and MIDI controller directly into separate USB ports on the laptop.

**If still dropping:** In DAW MIDI preferences, disable and re-enable the MIDI device.

---

## Feedback Loop (Loud Screech)

**Cause:** Mic input is being routed back through the monitors which the mic then picks up.

**Fix (immediately):** Mute the monitor speakers or the mic channel.

**Prevention:** Always use headphones when recording with a live mic, or point the mic away from the speakers and keep monitor volume low.

---

## Crackling / Glitchy Audio

**Cause A:** Buffer underrun (CPU can't keep up). **Fix:** Increase buffer size to 256 or freeze heavy tracks.

**Cause B:** Faulty cable. **Fix:** Swap the cable — this is the most common cause and the easiest to overlook.

**Cause C:** USB power issue on interface. **Fix:** Use the interface's external power supply if available.

---

## Interface Not Recognised After Sleep

**Fix:** Unplug and replug the interface USB. If the DAW is open, quit and reopen it. This is a known macOS/USB issue — no permanent fix, just a 10-second workaround.

---

## USB Audio Device Conflicts

**Symptom:** Random crackling, dropouts, or the interface switching sample rates mid-session.

**Fix:** In macOS Audio MIDI Setup, ensure all USB audio devices are set to the same sample rate (48 kHz). Mismatched rates cause the OS to resample constantly, causing glitches.
