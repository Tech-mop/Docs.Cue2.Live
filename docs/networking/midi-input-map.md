---
sidebar_label: MIDI Input Map
title: MIDI Input Map
cue2_version: v0.2.0:Heaviside
description: Choose which MIDI message triggers each app action.
---

# MIDI Input Map

**Settings → Connections → MIDI → MIDI Input Map.** Gives each app action (GO, Stop All, Save, Undo…) a MIDI message, so a foot pedal, keyboard or control surface can run the show. These are the same actions as the [keyboard shortcuts](../getting-started/keyboard-shortcuts.md). The map is saved with the show.

You need at least one MIDI input added and **Enable MIDI** on. See [MIDI overview](./midi-overview.md).

## Editing

1. Click the action's binding button (it shows **None**).
2. Press the key, pad or pedal. Cue2 captures the message. **Esc** cancels.

**Reset** returns to the default (no MIDI) and **Clear** removes the binding. There are no factory MIDI bindings.

A MIDI message that matches an Input Map binding **and** a [cue MIDI trigger](./cue-midi-triggers.md) does both.

## Related

- [MIDI trigger tutorial](../tutorials/midi-trigger.md)
- [MIDI overview](./midi-overview.md)
