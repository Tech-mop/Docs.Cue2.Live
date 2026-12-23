---
sidebar_label: Triggers
title: Triggers
cue2_version: v0.2.0:Heaviside
description: Start a cue from a hotkey, the time of day, MIDI, OSC or timecode.
---

# Triggers

Besides the main **GO**, any cue can start itself from a **trigger**. Triggers are set in the **Triggers** section of the [Shell inspector](./inspector.md#shell-inspector) and saved with the show.

Things that apply to every trigger:

- The trigger's checkbox must be ticked **and** the cue must be **armed**.
- A trigger starts the cue (and anything it continues into) **without moving the playhead**. Your standby cue stays where it was.
- Triggers work on cues in any cuelist tab and on [button boards](./button-boards.md).
- [Double Go Protection](../settings/general.md#playback) applies to OSC triggers. Hotkey, clock, MIDI and timecode triggers are not blocked by it.
- Each trigger has a reset button that clears it back to "no trigger".

<!-- IMAGE: fundamentals/shell-triggers.png
     Caption: Triggers section of the Shell inspector.
     TODO: capture (see docs/meta/image-checklist.md, FUN-TRG-01)
-->

## Hotkey

1. Tick **Hotkey**.
2. Click the binding button (it shows **None**) and press the key, with any Ctrl / Shift / Alt / Cmd modifiers. **Esc** cancels.

Several cues can share a hotkey; they all start. A cue hotkey is separate from the app shortcuts in [Input Map](../getting-started/keyboard-shortcuts.md), so avoid keys you already use for GO or Stop. Hotkeys do not fire while you are typing in a text field.

## Clock

Starts the cue at a time of day on the computer's local clock.

| Field | Meaning |
|-------|---------|
| Time | `14:30`, `14:30:00` or `2:30 PM`. Leave empty for none. |
| Days | Which weekdays it may fire. Default **Every day**. |

Useful for preshow music, an auto house-open announcement, or an installation that runs on a schedule. Cue2 must be running with the show open at that time.

## MIDI

Starts the cue when a matching MIDI message arrives on any [session MIDI input](../networking/midi-overview.md).

| Field | Meaning |
|-------|---------|
| **Capture** | Press, then send the message from your device. Cue2 fills in the fields. Esc or a second click cancels. |
| Type | **Note On**, **Note Off**, **CC** or **Program**. |
| Channel | 1–16, or **0** for any channel. |
| Data1 | Note, CC or program number (0–127). |
| **Val** | Tick to also require an exact velocity or CC value, set in the box beside it. |

See [Cue MIDI triggers](../networking/cue-midi-triggers.md).

## OSC

Starts the cue when Cue2 receives an OSC message at this exact address, e.g. `/sfx/door`. The match is case-sensitive and arguments are ignored. [OSC listening](../networking/osc-listen.md) must be on.

This is separate from the app-wide [OSC Input Map](../networking/osc-input-map.md) and the [built-in OSC commands](../networking/osc-command-reference.md) such as `/GoNum`.

## Timecode

Starts the cue when a timecode clock reaches a time.

| Field | Meaning |
|-------|---------|
| Clock | Any session timecode input or output. See [Timecode settings](../settings/timecode.md). |
| Time | `HH:MM:SS:FF`, or shorter: `12:20` is 12 s 20 f, `3:12:20` is 3 m 12 s 20 f, `200` is 200 seconds. |

The cue fires when the clock lands on that frame or runs forward past it. Sitting on the frame does not fire it again, but rewinding and playing through it does. When an incoming clock first locks, or re-locks after a dropout, earlier times are not fired all at once; Cue2 only fires times it actually runs through after lock.

## Related

- [Armed & status](../reference/armed-and-status.md)
- [OSC overview](../networking/osc-overview.md)
- [MIDI overview](../networking/midi-overview.md)
- [Timecode settings](../settings/timecode.md)
