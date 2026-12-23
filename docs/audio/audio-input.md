---
sidebar_label: Audio input cues
title: Audio input cues
cue2_version: v0.2.0:Heaviside
description: Route live microphone or line inputs through a cue, with output, routing, volume and fades.
---

# Audio input cues

An **audio input cue** passes live sound from a recording device (a microphone, line input, or a virtual device) through Cue2 while the cue is active. Use it for a live mic that should only be open during a scene, a backstage feed, or a sound source from another computer.

The input goes through the same output, routing matrix, volume and fades as a file-based audio cue.

## Before you start: make an input patch

Inputs are grouped into **input patches** in **Settings → Audio → Audio Input**. A cue uses a whole patch.

1. Open **Settings → Audio → Audio Input** and press **New patch**.
2. Name the patch, for example `Stage mics`.
3. Press **Add channel** for each input you need (up to 64 per patch).
4. For each channel, pick the **device** and the device **channel** (numbering starts at 1).
5. Set a **trim** per channel if needed, and a **submaster trim** for the whole patch.

See [Settings → Audio Input](../settings/audio-input.md) for every control on that page.

<!-- IMAGE: settings/audio-input-patch.png
     Caption: An audio input patch with two channels, trims and meters.
     TODO: capture (see docs/meta/image-checklist.md, SET-AIN-01)
-->

## Making an audio input cue

1. Create a cue (**Edit → Create Cue**) and open the **Audio** inspector tab.
2. Under **Select File**, open the **Audio Input** menu and choose your input patch. (The menu is hidden if the cue already has an audio file.)
3. Choose an **Output** patch or device, the same way as for an [audio file cue](./audio-components.md#output).
4. Set the volume, fades and **Duration** (see below).

**Setup Audio Inputs** next to the menu opens the Audio Input settings page.

A cue cannot hold both an audio file and an audio input. To go back to a file, remove the input with **Delete** and choose a file.

## What is different from a file cue

| Field | For an input cue |
|-------|------------------|
| **Select File / URL** | Hidden. |
| **Duration** | How long the input stays open. Blank or `0` means it stays open until the cue is stopped. |
| **Volume** | Same as a file cue. |
| **Pan** | Not shown. |
| **Fade in / Fade out** | Same as a file cue, including the curve menus. |
| **Rate, Pitch, Loop, Playcount, Timeline** | Not available. |
| **Routing Matrix** | One mono row called **Submaster**, sent at 0 dB to every output bus by default. |

While the cue plays, every channel of the input patch (after its trims) is summed to the mono submaster, then routed by the matrix to the cue's output. With **Settings → Audio → Level meters** on, a level meter shows in the active cue's progress row.

## Tips

- **Feedback.** An open mic through speakers can feed back. Start with the cue volume low and fade it in.
- **Latency.** Live input passes through Cue2's audio buffers. For the lowest delay, set **Settings → Audio → Latency preset** to **Prefer low latency** and use a low device buffer size in your audio driver.
- **Devices.** Check the meters on the Audio Input page before the show. A channel with no device or a disconnected device shows no level.

## Related

- [Settings → Audio Input](../settings/audio-input.md)
- [Audio cues](./audio-components.md)
- [Cue routing matrix](./routing-matrix.md)
