---
sidebar_label: Armed & status
title: Armed and status behaviour
cue2_version: v0.2.0:Heaviside
description: Armed, Skip if disarmed, Only one active instance, Solo, and the issue marker.
---

# Armed and status behaviour

## Armed

| State | On GO |
|-------|-------|
| **Armed** | Runs normally: pre-wait, then content. |
| **Disarmed** | Plays nothing; the playhead moves on. |

Disarmed cues also ignore all their [triggers](../fundamentals/triggers.md) (hotkey, clock, MIDI, OSC, timecode), are skipped when a control cue GOs them, and are skipped on a [button board](../fundamentals/button-boards.md). Use disarming to cut a cue for one performance without deleting it.

## Skip if disarmed

When a cue is disarmed **and** has **Skip if disarmed** ticked, GO on the cue before it moves the playhead straight past it to the next cue that can play, rather than stopping on the disarmed cue.

## Only one active instance

When ticked, a new GO hard-stops any copy of this cue that is still playing before starting again. When off (default), GOing a playing cue starts a second copy on top.

## Solo

Stops other playing cues when this cue starts: **Stop all** or **Stop current list**. See [Cues](../fundamentals/cues.md#solo).

## Issue marker

A cuelist row shows a warning marker when the cue has a problem Cue2 can detect, for example a media file that is missing. Hover it to read the problem. It clears once the problem is fixed. In the Audio and Visual inspectors, a missing file's path is outlined in red.

## Related

- [Cues](../fundamentals/cues.md)
- [Cuelist](../fundamentals/cuelist.md)
