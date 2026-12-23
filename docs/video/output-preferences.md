---
sidebar_label: Output preferences
title: Video output preferences
cue2_version: v0.2.0:Heaviside
description: Quality mode, preview scale, and vsync.
---

# Video output preferences

## Quality mode (house outputs)

| Mode | Prefetch frames | Low water | Max lateness | Max present/tick | Early tolerance |
|------|-----------------|-----------|--------------|------------------|-----------------|
| **Prefer quality** | 8 | 4 | 40 ms | 6 | 8 ms |
| **Balanced** (default) | 6 | 3 | 80 ms | 4 | 8 ms |
| **Prefer performance** | 3 | 1 | 120 ms | 2 | 12 ms |

- **Max lateness:** a frame shown later than this is counted as late in the diagnostics. It is not dropped because of this.  
- **Early tolerance:** a frame may present slightly early to absorb jitter.  

## Hardware decode

| Mode | What it does |
|------|--------------|
| **Auto** (default) | Uses the graphics card's video decoder when the file and driver allow it, and falls back to the CPU otherwise. |
| **Off** | Always decodes on the CPU. Try this if a video shows corruption or fails to open with Auto. |

Applies the next time a video opens. On Linux, GPU decode needs VAAPI (`libva`); without it Cue2 decodes on the CPU.

## Preview quality

Inspector preview scale only: **Full / Half / Quarter**. Never affects house outputs.

## VSync mode (output windows)

| Mode | Intent |
|------|--------|
| **Prefer VSync** (default) | Less tearing, more present latency |
| **Off** | Lower latency, possible tearing |
| **Low latency** | Mailbox/adaptive-style when the backend allows |

## Background colour

Solid colour behind layers on output windows (default black).

All the settings on this page are saved with the show.

## Related

- [Technical decode & present](./technical-decode-and-present.md)  
- [Settings → Video/Image](../settings/video-output.md)  
