---
sidebar_label: Embedded audio
title: Embedded audio on video
cue2_version: v0.2.0:Heaviside
description: Play the soundtrack of a video file through Cue2's audio outputs.
---

# Embedded audio on video

When a video file has a soundtrack, the **Use Audio** section of the Visual inspector plays it through the same audio engine as audio cues: output patches, routing matrix, master volume and latency settings all apply.

| Field | What it does |
|-------|--------------|
| **Use Audio** | Plays the file's sound. On by default for new video cues ([Video Defaults](../settings/component-defaults.md#video-defaults)). |
| **Output** | Output patch or device, as for [audio cues](../audio/audio-components.md#output). |
| **Volume** | Level of the soundtrack. |
| **Pan** | Stereo soundtracks only. |
| **Keep Pitch** | Holds musical pitch when the video's **Rate** changes. |
| **Pitch** | Pitch shift in cents (100 cents = 1 semitone). |
| **Routing Matrix** | Which soundtrack channels go to which output buses. See [Cue routing matrix](../audio/routing-matrix.md). |

Rate, Keep Pitch and Pitch only matter when the file has sound and Use Audio is on. The [video timeline](../audio/timeline.md#video-timeline) can also change volume and pitch across the file.

## Tips

- Route video sound to the same output patch as your music cues so levels behave the same.
- If a separate audio cue carries the soundtrack, turn **Use Audio** off so it doesn't play twice.
- If the video's sound runs out before the picture, the picture keeps going to the end.

## Related

- [Audio signal path](../audio/technical-signal-path.md)
- [Video cues](./video-components.md)
