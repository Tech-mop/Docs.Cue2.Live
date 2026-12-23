---
sidebar_label: Video cues
title: Video cues
cue2_version: v0.2.0:Heaviside
description: Play a video or show a still image on a target layer, and every field of the Visual inspector.
---

# Video cues

A **video component** plays a movie, or shows a **still image**, on a [target layer](./canvas-screens-layers.md). It is edited in the **Visual** inspector tab.

## Making a video cue

1. Make sure you have at least one screen and one target layer in the [Canvas Editor](../settings/canvas-editor.md).
2. Drag a video or image file onto the cuelist (see [Importing media](../fundamentals/importing-media.md)), or create a cue and press **Select File** in the Visual tab. You can also drop a file onto the URL field.
3. Choose the **Target Layer**.
4. GO.

<!-- IMAGE: video/video-inspector.png
     Caption: Visual inspector with a video loaded, preview, rate and Use Audio section.
     TODO: capture (see docs/meta/image-checklist.md, VID-INS-01)
-->

## The Visual inspector

### File

| Field | What it does |
|-------|--------------|
| **Select File** / URL | The file. The line under it shows the size and codec (and `CC×n` if it has captions). A missing file is outlined in red. **Select File** opens in the folder of the cue's current file, or else the last folder you picked a media file from. If Cue2 can't read the file you choose or type, it logs the reason, does not add it, and puts the previous path back. |
| **Delete** | Removes the video component from the cue. |

### Times (video only)

| Field | What it does |
|-------|--------------|
| **Start Time** / **End Time** | Play only part of the file. |
| **Duration** | Length of one pass between start and end, at the cue's rate. |
| **File Duration** | Length of the whole file. |

For a **still image**, **Duration** is how long it stays up. `0` means until the cue is stopped.

### Picture

| Field | What it does |
|-------|--------------|
| **Target Layer** | Which canvas layer to draw on. With **(select layer)** nothing appears on the outputs. |
| **Expand** | How big the picture is inside the layer. See [Layout](./layout.md). Default **Ignore Size**. |
| **Stretch** | How it fits. Default **Keep Aspect Centered**. |
| **Opacity** | 0–100 %. |

Expand, Stretch and Opacity changes also apply to a cue that is already playing.

### Playback

| Field | What it does |
|-------|--------------|
| **Loop** | Repeat until stopped. Overrides Playcount. |
| **Playcount** | How many times it plays, then stops. |
| **Rate** | Playback speed, 0.1–8. `0.5` is half speed. Changes the cue's length. |
| **Fade in** / **Fade out** | Fade times with a curve menu each (Linear, S-Curve, Exponential, Logarithmic). Fade out `0` uses the session Stop fade when stopped. Fades affect both picture and sound. |

### Preview

A small preview of the file. It never affects the house outputs. Its quality is set in **Settings → Video/Image → Preview quality**.

### Timeline (video only)

Nodes, loop regions, rate and opacity changes across the file. It works like the [audio timeline](../audio/timeline.md#video-timeline). Hidden for still images.

### Captions

Shown when the file has text subtitles, or a subtitle file sits next to it. See [Subtitles](./subtitles.md).

### Use Audio

If the file has sound, tick **Use Audio** to play it. See [Embedded audio](./embedded-audio.md) for **Output**, **Volume**, **Pan**, **Keep Pitch**, **Pitch** and **Routing Matrix**.

:::note Changed in 0.2
The **Scale / Offset** row has been removed (it never had an effect). Size and position the picture with Expand and Stretch, and with the layer itself.
:::

## Related

- [Layout](./layout.md)
- [Canvas, screens & layers](./canvas-screens-layers.md)
- [Audio timeline](../audio/timeline.md)
- [Formats & images](./formats-and-images.md)
