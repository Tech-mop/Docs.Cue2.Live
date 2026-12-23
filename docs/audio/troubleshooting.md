---
sidebar_label: Troubleshooting
title: Audio troubleshooting
cue2_version: v0.2.0:Heaviside
description: Common audio problems and how to fix them.
---

# Audio troubleshooting

Open **View → Log** first. Most problems leave a clear message there.

| Problem | What to check |
|---------|---------------|
| **No sound** | The cue has an **Output** (patch or direct device). The patch has a device added and routes in its grid. Cue volume, matrix cells, patch volume and master volume are not at −60 dB. **View → Mute All Audio** is off. The cue is armed. The operating system's own mixer is not muted. |
| **Sound comes out of the wrong speakers** | The cue's routing matrix, then the patch grid. After moving to another machine, device names may differ: re-add the device in the patch. |
| **A device with many channels won't open** | Cue2 can open up to 64 output channels. On Linux, PulseAudio stops at 32; use ALSA or PipeWire. |
| **Crackles or dropouts** | Set **Settings → Audio → Latency preset** to **Prefer stability**. Reduce the number of heavy files starting at once. Check disk speed, especially on network or USB drives. |
| **GO feels late** | Check the cue's pre-wait. Turn on **Preload standby cue** (Settings → General) so the next cue is opened before GO. |
| **Clicks at start or seek** | Raise **Declick ramp** a little. Add a short fade in. |
| **Rate or pitch sounds rough** | Very large rate or pitch changes with **Keep Pitch** on can sound processed. Keep changes moderate, or bake extreme changes into the file. |
| **Live input feeds back** | Lower the input cue's volume and fade it in. Check what the mic can hear. |
| **Linear Timecode output stops when cues play** | The LTC output is on a playback device that is also used by cue audio. Look for the ⚠ next to it in Settings → Connections → Timecode and give LTC its own device. |
| **Missing file** | **File → Show Files → Check File Presence**. Look for red-bordered URL fields in the inspector. |
| **"Startup error" dialog naming FFmpeg or SDL** | A system library did not load. Audio playback or devices may not work. The dialog lists what is affected and where Cue2 looked. Choose **Restart** to try again, or reinstall Cue2. |

When you report a bug, attach `cue2.log` and `Cue2System.log` from the [log folder](../index.md#bug-reports-feedback-and-suggestions).

## Related

- [Playback preferences](./playback-preferences.md)
- [Technical: decode & buffers](./technical-decode-and-buffers.md)
- [FAQ](../reference/faq.md)
