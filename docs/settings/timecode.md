---
sidebar_label: Timecode
title: Timecode
cue2_version: v0.2.0:Heaviside
description: Receive and send timecode (MTC, LTC, OSC), run internal clocks, and fire cues from timecode.
---

# Timecode

**Settings → Connections → Timecode.** Cue2 can **receive** timecode from other equipment, **generate** its own clocks, and **send** timecode out. Cues can then fire at a timecode time with a [timecode trigger](../fundamentals/triggers.md#timecode), and cues can play, pause and set clocks with a [timecode control component](../control/timecode-control.md). Everything on this page is saved with the show.

<!-- IMAGE: settings/timecode.png
     Caption: Timecode settings with one LTC input, one internal output and their clock cards.
     TODO: capture (see docs/meta/image-checklist.md, SET-TC-01)
-->

## Turning it on

Switch on **Enable Timecode**. Until it is on, internal clocks don't run and nothing is sent. The status beside the switch shows how many inputs and outputs the show has.

## Inputs (receive)

Pick a type from **Add input:**.

| Type | Source |
|------|--------|
| **MIDI Timecode** (MTC) | A MIDI input port. |
| **Linear Timecode** (LTC) | An audio input device and channel (**Ch**). |
| **OSC** | An OSC address, default `/timecode`. Needs the [OSC listener](../networking/osc-listen.md) on. |

An OSC timecode input also accepts `/tc` and `/time/timecode`. Send either one string argument `"HH:MM:SS:FF"` or four integers: hours, minutes, seconds, frames.

## Outputs (generate or send)

Pick a type from **Add output:**.

| Type | What it is |
|------|-----------|
| **Internal** | A free-running clock inside Cue2. Play, pause and set it from cues or the clock card. Nothing is sent. |
| **System Clock** | The computer's time of day, as timecode. Can't be paused or set. |
| **MIDI Timecode** (MTC) | A clock sent out of a MIDI output port. |
| **Linear Timecode** (LTC) | A clock sent as audio on a device channel (**Ch**). |
| **OSC** | A clock sent to an [OSC connection](../networking/osc-connections.md) (the first one if none is chosen). |

An OSC output sends `/timecode` with the time as a string, then hours, minutes, seconds, frames and the frame rate. While the time isn't changing it is only re-sent every 200 ms.

## Columns

| Column | Meaning |
|--------|---------|
| **Name** | Shown in trigger and control menus. |
| **Type** | MTC, LTC, OSC, Internal or System Clock. |
| **Rate** | 24, 25, 29.97 drop-frame, 29.97 non-drop or 30 fps. Match the other equipment. |
| **Source** / **Destination** | Device, port, address or connection, depending on type. |
| **Ch** | Audio channel, for LTC. |
| **Hdr** | Show this clock on the right of the GO header. |
| Status | **Locked**, **No source** or **Idle** for inputs; **Running**, **Stopped** or **Off** for outputs. |
| ⚠ | This LTC output uses an audio device that cue audio also plays on. Use a separate device or channel so LTC doesn't end up in your show sound. |

The delete button removes the input or output. Cues that use it will show it as missing.

## Clock cards

The **Timecode** section at the bottom shows a live clock for every input and output. Output clocks have **Play**, **Pause** and **Reset** buttons for testing.

## Typing timecode times

Anywhere Cue2 asks for a timecode time you can type it in full (`01:02:03:04`) or short:

| You type | Means |
|----------|-------|
| `12:20` | 12 seconds, 20 frames |
| `3:12:20` | 3 minutes, 12 seconds, 20 frames |
| `200` | 200 seconds |

## Related

- [Triggers: Timecode](../fundamentals/triggers.md#timecode)
- [Timecode control](../control/timecode-control.md)
- [MIDI overview](../networking/midi-overview.md)
