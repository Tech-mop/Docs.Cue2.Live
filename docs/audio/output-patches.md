---
sidebar_label: Output patches
title: Audio output patches
cue2_version: v0.2.0:Heaviside
description: Named output patches that map a cue's buses to the channels of your audio interfaces.
---

# Audio output patches

An **audio output patch** sits between your cues and your audio hardware. It has a list of named **buses** (for example `Left`, `Right`, `Sub`, `Foldback`) and a grid that sends each bus to one or more **hardware channels** on one or more playback devices.

Cues send sound to the patch's buses through their [routing matrix](./routing-matrix.md). The patch decides where those buses come out. If you move the show to another venue, you only re-patch here, not in every cue.

```text
Cue (file channels) ── routing matrix ──► Patch buses ── patch grid ──► Device channels
```

## Where to find it

**Settings → Audio → Audio Output Patch**, or **Setup Audio Patches** next to the Output menu in the Audio and Visual inspectors.

<!-- IMAGE: audio/output-patch-matrix.png
     Caption: Audio output patch editor (grid view).
-->
![Output patch editor](/img/docs/audio/output-patch-matrix.png)

## The default patch

A new show gets one patch called **Default Patch** with two buses, **Left** and **Right**, routed to the first two outputs of your computer's default playback device. If that device can't be opened, the patch is created empty so you can add a device yourself.

## Patch controls

| Control | What it does |
|---------|--------------|
| **New Patch** | Adds a patch with Left and Right buses. |
| **▼ / ▶** | Shows or hides the patch's routing. |
| **Name** | The name cues show in their Output menu. |
| **Volume** | A submaster for everything on this patch, in dB. Drag up and down to scrub. Applied after cue volume and before the device. |
| **Refresh** | Re-reads the device list. |
| **Delete Patch** | Removes the patch. Cues that used it show **Missing patch**. |
| **Output device** menu | Adds a playback device to this patch. |
| **Grid / List** | Switches between the routing grid and a list of every bus → device channel route. |
| **Add Channel +** | Adds a bus, named `Ch3`, `Ch4` and so on from the current count. Rename it in the bus header. |

A patch can have up to **64 buses**.

## Adding devices

Devices are only shown in the grid once you add them. Pick a device from **Output device**. Cue2 opens it and adds a column for every hardware channel, with nothing routed yet. Devices already in the patch are left out of the menu. To take a device out, use the remove button on its header.

## Routing in the grid

- Rows are the patch's buses. Columns are hardware channels, grouped by device.
- Click a cell to route that bus to that channel. Click again to remove the route. Click and drag to paint several cells.
- One bus can go to many channels, and many buses can share one channel.
- Large devices are split into collapsible groups of 8 channels.
- Headers stay in place while you scroll.

The **List** view shows the same routes as text, which is handy for checking a big patch.

## Many-channel devices

Cue2 can open devices with up to 64 output channels on Windows, macOS and Linux (for example Dante Virtual Soundcard or a large MADI interface). On Linux, PulseAudio stops at 32 channels; use ALSA or PipeWire to reach 64.

## Undo and saving

Patch changes are part of the show. They can be undone, are saved in the `.c2` file, and can be stored and recalled with **Store / Recall Settings**. Open cues update their Output menu and routing matrix straight away when you change a patch.

## Related

- [Cue routing matrix](./routing-matrix.md)
- [Settings → Audio Output Patch](../settings/audio-output-patch.md)
- [Audio routing tutorial](../tutorials/audio-routing.md)
- [Technical: mixing](./technical-mixing.md)
