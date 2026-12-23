---
sidebar_label: Cue MIDI triggers
title: Cue MIDI triggers
cue2_version: v0.2.0:Heaviside
description: GO a particular cue from a MIDI note, CC or program change.
---

# Cue MIDI triggers

A cue MIDI trigger GOs one cue when a matching message arrives on any session MIDI input. It is set in the **Triggers** section of the Shell inspector. The cue must be armed and the **MIDI** box ticked.

| Field | Meaning |
|-------|---------|
| **Capture** | Press, then send the message. Cue2 fills in the fields. Esc cancels. |
| Type | **Note On**, **Note Off**, **CC** or **Program**. |
| Channel | 1–16, or **0** for any channel. |
| Data1 | Note, CC or program number (0–127). |
| **Val** | Tick to also require an exact velocity or CC value. Without it, any value matches. |

Tip: for a CC from a fader or button that sends 127 on press and 0 on release, tick **Val** and set 127, or the cue will fire twice.

## Related

- [Triggers](../fundamentals/triggers.md)
- [MIDI trigger tutorial](../tutorials/midi-trigger.md)
- [MIDI Input Map](./midi-input-map.md)
