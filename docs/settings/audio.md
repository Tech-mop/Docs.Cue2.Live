---
sidebar_label: Audio
title: Audio settings
cue2_version: v0.2.0:Heaviside
description: Latency, declick, level meters, master volume and mute, output protection and open devices.
---

# Audio settings

**Settings → Audio.** Saved with the show, except **Mute all outputs**. Output routing is on [Audio Output Patch](./audio-output-patch.md) and live inputs on [Audio Input](./audio-input.md).

## Performance

| Setting | Default | What it does |
|---------|---------|--------------|
| **Latency preset** | Balanced | **Prefer low latency** keeps buffers short so cues start sooner. **Prefer stability** uses bigger buffers so many cues at once don't drop out. |
| **Declick ramp** | 8 ms | A very short fade-in after start, seek and resume to stop clicks (0–50 ms, 0 = off). Applies the next time a cue starts. |

## Display

| Setting | Default | What it does |
|---------|---------|--------------|
| **Level meters** – Show on active cues | On | A thin meter above the progress bar of each playing audio cue, video with audio and audio input. |

## Master output

| Setting | Default | What it does |
|---------|---------|--------------|
| **Master volume** | 0 dB | Gain on all cue audio, including video sound. |
| **Master mute** – Mute all outputs | Off | Silences all cue audio straight away without touching the master volume. Not saved. Also in **View → Mute All Audio**. |

## Output protection

Applied to each cue after mixing.

| Setting | Default | What it does |
|---------|---------|--------------|
| **Max level** | 0 dB | Peaks above this level are clamped (−24 to 0 dB). |
| **Min level (silence)** | −90 dB | Anything quieter becomes digital silence (−120 to −20 dB). −120 dB effectively turns it off. |

These work per cue. Several loud cues still add up on the device, so leave headroom in your levels.

## Open devices

Lists the audio devices Cue2 has open with their sample rate, bit depth, channel count and buffer size. **Refresh device list** rescans after you plug in an interface.

## Related

- [Playback preferences](../audio/playback-preferences.md)
- [Technical: decode & buffers](../audio/technical-decode-and-buffers.md)
