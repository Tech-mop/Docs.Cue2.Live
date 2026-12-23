---
sidebar_label: MIDI output
title: MIDI output
cue2_version: v0.2.0:Heaviside
description: Send a MIDI note, control change or program change when a cue runs.
---

# MIDI output

A **MIDI output** component sends one MIDI message when its cue runs, for example to change a program on a keyboard rig or trigger a sampler.

## Adding one

1. Add the MIDI output port to the show in **Settings → Connections → MIDI** and turn on **Enable MIDI**. See [MIDI overview](../networking/midi-overview.md).
2. Select the cue and open the **Connection** tab.
3. Choose `MIDI Output - <port>` from **Select Connection**.

| Field | What it does |
|-------|--------------|
| **Device** | The MIDI output port. |
| Message type | **Note On**, **Note Off**, **CC** (control change) or **Program** (program change). |
| Channel | 1–16. |
| Data 1 | Note, controller or program number (0–127). |
| Data 2 | Velocity or controller value (0–127). Not used for Program. Default 100. |
| **Note length (s)** | For Note On: if more than 0, a Note Off is sent after this many seconds. |
| **Test Send** | Sends the message now. |

Use **Panic** on the MIDI settings page (or OSC `/MidiPanic`) to silence stuck notes.

## Related

- [MIDI overview](../networking/midi-overview.md)
- [Cue MIDI triggers](../networking/cue-midi-triggers.md)
