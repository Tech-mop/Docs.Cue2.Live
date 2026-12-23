---
sidebar_label: Video/Image
title: Video/Image settings
cue2_version: v0.2.0:Heaviside
description: Close displays, blackout, output background, decode and preview quality, hardware decode and vsync.
---

# Video/Image settings

**Settings → Video/Image.** Screen and layer layout is on the [Canvas Editor](./canvas-editor.md) page under it.

<!-- IMAGE: settings/video-image.png
     Caption: Settings → Video/Image.
     TODO: capture (see docs/meta/image-checklist.md, SET-VID-01)
-->

## Live output control

Not saved with the show. They reset when you reopen Cue2.

| Setting | What it does |
|---------|--------------|
| **Disable output** – Close all displays | Closes every output window but keeps your canvas layout. Cues still run; nothing shows on the house screens. Also in **View → Close Displays**. |
| **Blackout** – Black out all layers | Keeps output windows open and covers everything with black, without stopping cues. Also in **View → Blackout Video**. |

## Appearance (show)

| Setting | Default | What it does |
|---------|---------|--------------|
| **Output background** | Black | The colour behind all layers on every output window. |

## Performance (show)

| Setting | Default | What it does |
|---------|---------|--------------|
| **Decode / present** | Balanced | **Prefer quality**, **Balanced** or **Prefer performance**. How far ahead video is decoded and how hard Cue2 works to show every frame. |
| **Hardware decode** | Auto | **Auto** uses the GPU decoder when possible; **Off** stays on the CPU. Applies next time a video opens. |
| **Preview quality** | Full | **Full**, **Half** or **Quarter** resolution for the inspector preview. Never affects house outputs. |
| **Output vsync** | Prefer VSync | **Prefer VSync** avoids tearing. **Off** or **Low latency** can reduce delay on projectors but may tear. |

The numbers behind each mode are in [Video output preferences](../video/output-preferences.md).

## Related

- [Canvas Editor](./canvas-editor.md)
- [Video troubleshooting](../video/troubleshooting.md)
