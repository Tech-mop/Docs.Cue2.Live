---
sidebar_label: Timecode control
title: Timecode control
cue2_version: v0.2.0:Heaviside
description: Play, pause, set or offset a timecode output from a cue.
---

# Timecode control

A **timecode** component controls one of the show's [timecode outputs](../settings/timecode.md#outputs-generate-or-send) when its cue runs: start it, stop it, or move it. Use it to run a lighting or video timeline from Cue2, or to drive Cue2's own timecode-triggered cues from an internal clock.

## Adding one

1. Add an output in **Settings → Connections → Timecode** (for example an **Internal** clock or an **LTC** output) and switch on **Enable Timecode**.
2. Select the cue and open the **Connection** tab.
3. Choose `Timecode - <name>` from **Select Connection**.

<!-- IMAGE: control/timecode-card.png
     Caption: Timecode card in the Connection inspector, set to Play Duration.
     TODO: capture (see docs/meta/image-checklist.md, CTL-TC-01)
-->

## Actions

| Action | What it does | Options |
|--------|--------------|---------|
| **Play** | Starts the clock running from where it is. | Tick **Set time** to jump to a time first. |
| **Pause** | Stops the clock where it is. An LTC output keeps sending the held frame. | |
| **Set Time** | Jumps the clock to a time. | Time |
| **Offset Time** | Moves the clock forward or back, e.g. `-200` for 200 s back or `10:00` for 10 s forward. | Offset (default 10 s) |
| **Play Duration** | Plays for a set time, then pauses. `0` plays without stopping. | Optional **Set time**; Duration (default 10 s) |

Times can be typed short: `12:20` is 12 s 20 frames, `3:12:20` is 3 min 12 s 20 frames, `200` is 200 seconds.

If a Play Duration cue started a stopped clock and you stop the cue, the clock pauses too.

**System Clock** outputs follow the time of day and can't be played, paused or set.

## Related

- [Timecode settings](../settings/timecode.md)
- [Triggers: Timecode](../fundamentals/triggers.md#timecode)
