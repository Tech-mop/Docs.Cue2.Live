---
sidebar_label: MIDI overview
title: MIDI overview
cue2_version: v0.2.0:Heaviside
description: Add MIDI devices to a show, monitor MIDI, and send Panic.
---

# MIDI overview

```text
MIDI inputs  → MIDI Input Map (GO, Stop All, Save…)
             → Cue MIDI triggers (GO one cue)
             → MIDI timecode inputs
MIDI outputs ← MIDI output cues
             ← MIDI timecode outputs
             ← Panic
```

## Setting up

**Settings → Connections → MIDI.**

1. Choose devices from **Add input:** and **Add output:**. **Refresh** rescans after plugging something in.
2. Switch on **Enable MIDI** to open them all.

The device list is saved with the show. A device that isn't connected stays in the list (shown offline) until you remove it, and reconnects when it is plugged back in. Device names can differ between computers, so check this page when you move a show.

**Panic** sends All Notes Off and All Sound Off on every open output.

## MIDI Monitor

Tick **Listen** to print incoming MIDI at the bottom of the page. Use it to find out what a controller really sends. **Clear** empties it.

## Platform notes

MIDI works on Windows, macOS and Linux. On Linux it needs ALSA (`libasound.so.2`), which almost every desktop has. If MIDI can't start, Cue2 tells you in the **Startup error** dialog and carries on without it.

Cue2 does not play MIDI files (`.mid`).

## Related

- [MIDI Input Map](./midi-input-map.md)
- [Cue MIDI triggers](./cue-midi-triggers.md)
- [MIDI output](../control/midi-output.md)
