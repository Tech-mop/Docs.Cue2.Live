---
sidebar_label: Timing
title: Timing model
cue2_version: v0.2.0:Heaviside
description: Pre-wait, content duration, post-wait, and totals.
---

# Timing model

Every cue uses the same timing skeleton:

```text
|---- Pre-wait ----|======== Content ========|·· Post-wait ··|
                   ^                         ^
                   content phase starts      content completes
```

| Segment | Meaning |
|---------|---------|
| **Pre-wait** | Delay after the cue starts before components enter the content phase |
| **Content duration** | How long the content phase lasts (media, children, holds) |
| **Post-wait** | Used when **arming the next** cue in Continue/Follow — not a silent tail that blocks the operator by default |
| **Total duration** | Aggregate used in UI; looping audio may report open-ended totals |

## Where duration comes from

| Source | Behaviour |
|--------|-----------|
| Audio | `(end − start) ÷ rate × play count`, including any timeline regions that repeat and any rate changes along the timeline. Open-ended if the cue or a region loops. |
| Audio input | The hold **Duration** (`0` = until stopped) |
| Video | Same as audio for movies; **still images** use a **hold duration** (`0` = until stopped) |
| Text | **Duration** (`0` = until stopped) |
| Control | Instant, or the length of its fade, seek or layer move |
| Timecode control | Instant, or the **Play Duration** |
| OSC / MIDI | Instant |
| Children | Nested cues contribute to parent duration calculations |

## Waveforms and the timeline

The **Timeline** inspector tab draws a cue, its components and its children on a time axis. Audio and video bars show each timeline region at its real playing length, with its play count (∞ for a looping region). Waveforms inside the bars can be turned off with **Settings → General → Timeline waveforms** (default on). Waveform detail (4096 peaks by default) affects display only, not playback.

See [Timeline, nodes & loops](../audio/timeline.md) for the waveform timeline inside the Audio and Visual tabs.

## Pre-wait accuracy

Pre-waits allow for the short time a cue needs to open its media, so a cue with a pre-wait stays in step with its parent group and with cues started at the same time.

## Related

- [Cue sequences](./cue-sequences.md)
- [Audio cues](../audio/audio-components.md)
- [Video cues](../video/video-components.md)
