---
sidebar_label: System requirements
title: System requirements
cue2_version: v0.2.0:Heaviside
description: Supported platforms and hardware guidance for Cue2.
---

# System requirements

## Supported platforms

| Platform | Notes                                          |
|----------|------------------------------------------------|
| **Windows** | Windows 10 or later (x64; arm64 builds provided separately) |
| **macOS** | Apple Silicon (M1 or later). Intel Macs are not supported: Cue2 shows an **Unsupported hardware** message at startup, and audio, video and MIDI will not work. |
| **Linux** | Modern distributions with working audio and display stacks |

## Hardware guidance

Cue2 is designed for **low-latency GO** and multi-cue playback, but real performance depends on codec, resolution, channel count, and how many cues run at once.

| Workload | Recommendation |
|----------|----------------|
| Stereo audio, modest cue count | Typical modern laptop or desktop |
| Multi-channel audio + large patches | Prefer low-latency audio interfaces; use [Prefer stability](../audio/playback-preferences.md) if you hear underruns |
| HD / 4K / multi-layer video | A dedicated GPU helps: Cue2 can decode video on the GPU (**Hardware decode: Auto**) and converts the usual 8-bit H.264/HEVC colour on the GPU. Prefer wired displays; tune [video quality mode](../video/output-preferences.md) |
| Multi-screen canvases | Enough GPU memory and reliable display connections |

There is no fixed “minimum RAM” enforced by the app. Video prefetch rings and waveform generation use more memory with more simultaneous media.

## Media and MIDI libraries

Release packages include platform-specific **FFmpeg**, **SDL 3** and **RtMidi** libraries. If one fails to load, Cue2 shows a **Startup error** dialog (see [Install](./install.md#if-something-fails-to-load)):

- **FFmpeg** missing → audio and video playback and waveforms won't work.
- **SDL** missing or failing → no audio devices.
- **RtMidi** missing → MIDI devices won't open.

Builds ship a patched **SDL 3.4.2** so audio devices with more than 8 channels open on every platform. Output patches go up to **64 channels**. On Linux, PulseAudio stops at 32 channels; ALSA and PipeWire allow 64.

See [Building from source](../project/building.md) for developer packaging notes.

**Linux GPU video decode** uses VAAPI. If `libva` isn't installed, Cue2 decodes on the CPU instead.

**Linux MIDI** also needs system ALSA (`libasound.so.2`). Install `libasound2` or `libasound2t64` on Debian/Ubuntu if the MIDI native loads but devices never appear.

Accepted file **extensions** for browse/drop and practical codec notes live under:

- [Audio formats & metadata](../audio/formats-and-metadata.md)
- [Video formats & images](../video/formats-and-images.md)

## Displays and audio devices

- **Audio:** Cue2 finds audio devices through SDL. Add the devices you need to an [output patch](../audio/output-patches.md). Plugging or unplugging a device during playback is handled without crashing, but always check **Settings → Audio → Open devices** afterwards.
- **Video:** Output windows are set up per screen in the [Canvas Editor](../settings/canvas-editor.md). House outputs are separate from the main editing window. If a display is unplugged its output closes, and it reopens on that display when it comes back.

## Related

- [Install & first launch](./install.md)
- [Audio troubleshooting](../audio/troubleshooting.md)
- [Video troubleshooting](../video/troubleshooting.md)
