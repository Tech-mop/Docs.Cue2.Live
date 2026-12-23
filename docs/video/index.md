---
sidebar_label: Overview
title: Video and displays
cue2_version: v0.2.0:Heaviside
description: Video, image and text cues, the canvas, screens and layers, and how pictures reach the projector.
---

# Video and displays

Cue2 plays video files, still images and text to projectors and screens. Pictures go from **files → decoded frames → target layers → screens (output windows)**, all placed on one shared **canvas**.

```text
Video / image / text cue ──► target layer ──► canvas ──► screen ──► display
```

- Video and image cues are edited in the **Visual** inspector tab (called the Video tab in 0.1). Text cues use the **Text** tab.
- Layers and screens are set up once per show in **Settings → Video/Image → Canvas Editor**.
- A cue can hold one visual component and one text component, plus audio and control components.

| Page | Level |
|------|--------|
| [Video cues](./video-components.md) | Using |
| [Layout](./layout.md) | Using |
| [Embedded audio](./embedded-audio.md) | Using |
| [Text cues](./text-overlays.md) | Using |
| [Subtitles & captions](./subtitles.md) | Using |
| [Canvas, screens & layers](./canvas-screens-layers.md) | Using |
| [Output preferences](./output-preferences.md) | Using |
| [Audio & video timeline](../audio/timeline.md) | Using |
| [Technical: decode & present](./technical-decode-and-present.md) | Deep |
| [Technical: display graph](./technical-display-graph.md) | Deep |
| [Formats & images](./formats-and-images.md) | Reference |
| [Troubleshooting](./troubleshooting.md) | Support |
