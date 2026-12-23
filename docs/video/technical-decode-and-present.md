---
sidebar_label: Technical — Decode & present
title: Technical — Video decode and present
cue2_version: v0.2.0:Heaviside
description: Frame rings, master clock, lateness, and present ticks.
---

# Technical — Video decode and present

## Pipeline

```mermaid
flowchart TB
  File[Video file] --> Dec[Decoder thread: FFmpeg, GPU or CPU]
  Dec --> Conv[Prepare picture on the decoding thread]
  Conv --> Ring[Decoded frame ring]
  Ring --> Tick[Present tick]
  Clock[Master media clock] --> Tick
  Tick -->|newest frame that is due| Layer[Texture on target layer]
  Tick -->|older due frames| Release[Released, not shown]
  Tick -->|too early| Wait[Hold until due]
  Prefs[Decode / present mode] -.-> Ring
  Prefs -.-> Tick
```

## Decode

Each playing video has its own decoding thread, so many playing cues don't slow down the start of the next one.

- **Hardware decode** (Settings → Video/Image, default **Auto**) uses the graphics card's decoder when the file and driver allow it. If the GPU can't decode a file, Cue2 switches that file to multi-threaded software decoding and carries on from the same picture. On Linux, GPU decode needs VAAPI (`libva`).
- The decoder keeps the frame ring filled to **PrefetchTarget** frames and refills when it drops below **PrefetchLowWater**. Between refills it sleeps until the ring runs low (or 20 ms) rather than polling.
- A video that has fallen behind the clock **skips late pictures before converting them**, so the picture can catch up with the sound.

## Upload and colour

- Ordinary **8-bit 4:2:0** video (most H.264 and HEVC files) is uploaded as separate colour planes and converted to RGB on the GPU. This is what lets 4K hold its frame rate.
- **10-bit** video and still images upload a full RGBA frame.
- HD and 4K video follow the file's own **colour space** (BT.709 and so on), so pictures can look slightly different from 0.1.
- A video whose picture format changes part way through keeps displaying correctly.
- Fully transparent video (opacity or fade at 0) is not uploaded at all.

## Master clock

Each playback compares frame timestamps to its own **master media clock** (not wall time). Seeking moves the clock and refills the ring. Cues start as soon as two pictures (and about 100 ms of sound) are ready.

## Present tick

On every UI frame, the player looks at the frames that are due:

1. Frames up to **PresentEarlyToleranceUs** early count as due.
2. Of the due frames, only the **newest** is uploaded and shown; older ones are released. After a hitch the picture jumps to the right frame instead of rushing through several.
3. Frames shown later than **MaxLatenessUs** are counted as late in diagnostics; they are not dropped because of that.
4. If nothing is due yet, the player waits for the next tick.

## Tuning table

See [Output preferences](./output-preferences.md) for numeric defaults from `VideoPresentTuning.ForMode`.

## Embedded audio clock

When a video has sound and **Use Audio** is on, the sound is the master clock and the picture follows it. If the sound runs out before the picture, the clock switches to wall time from the last sound position so the remaining frames still play to the end.

## Failure modes

| Symptom | Mechanism |
|---------|-----------|
| Stutter | Slow disk or CPU; try **Hardware decode: Auto**, **Prefer quality**, or fewer simultaneous videos |
| High latency | Prefer quality + vsync; large rings |
| Tearing | VSync off |
| Black | Wrong or missing layer; opacity 0; decoder error (see the log) |
| Corrupt picture with Auto | Set **Hardware decode** to **Off** and reopen the video |

## Related modules

| Concern | Source areas |
|---------|----------------|
| Present tuning | `VideoPlaybackPrefs.cs` |
| Playback | `ActiveVideoPlayback.cs` |
| Decoder | `VideoSourceDecoder.cs` |
| Engine | `MediaEngine.cs` |

## Related

- [Display graph](./technical-display-graph.md)  
