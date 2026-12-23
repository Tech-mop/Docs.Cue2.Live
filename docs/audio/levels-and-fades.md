---
sidebar_label: Levels, pan & fades
title: Levels, pan, and fades
cue2_version: v0.2.0:Heaviside
description: Volume ranges, equal-power pan, fade curves, stop fades and level meters.
---

# Levels, pan, and fades

## Volume

Levels in Cue2 are shown and typed in **dB**:

| Where | Range | Default |
|-------|-------|---------|
| Cue volume (audio, video embedded audio, audio input) | −60 dB (silence) to +12 dB | 0 dB |
| Timeline node volume | relative to the cue, up to +12 dB | 0 dB |
| Routing matrix cells | −60 dB (off) to 0 dB | 0 dB on the default one-to-one map |
| Patch volume | dB submaster | 0 dB |
| Master volume (Settings → Audio) | dB | 0 dB |
| Audio input trims | −60 dB to +12 dB | 0 dB |

You can type a value or click and drag up and down on any dB field.

Cue volume is applied together with the session **master volume**, before pan and the routing matrix. Changes are heard immediately on playing cues.

## Pan (equal-power)

Pan works on **stereo** sources only. It runs before the routing matrix. Type `C` (centre), `L`, `R`, `L50`, `R25`, or a number from −100 (hard left) to 100 (hard right).

Cue2 uses an equal-power law:

- panning left keeps the left channel at full level and lowers the right channel,
- panning right keeps the right channel at full level and lowers the left channel,
- centre leaves both channels unchanged.

Sources that are not stereo ignore pan.

## Fade in and fade out

Audio, video and text cues each have a **Fade in** and **Fade out** time:

| Field | When it happens |
|-------|-----------------|
| **Fade in** | When the cue's content starts. |
| **Fade out** | At the natural end of the cue, and when the cue is stopped. |

A fade out of `0` means the cue stops immediately at its end. When the cue is stopped by the operator, a fade out of `0` uses the session **Stop Fade Out** instead.

If you stop a cue while it is still fading in, it fades out smoothly from the level it had reached.

## Fade curves

Every fade time has a **curve** menu beside it:

| Curve | Shape | Good for |
|-------|-------|----------|
| **Linear** | Straight line from silence to full. | General use; the default. |
| **S-Curve** | Slow at both ends, faster in the middle. | Smooth, natural sounding fades and crossfades. |
| **Exponential** | Stays quiet, then rises quickly near the end. | Fade-ins that should "arrive" late; fade-outs that drop away fast at first. |
| **Logarithmic** | Rises quickly, then eases into full level. | Fade-ins that need to be heard early. |

The waveform in the timeline draws the chosen curve. The same curves apply to video and text opacity fades.

## Stop fade

**Settings → General → Stop Fade Out** sets how long **Stop All** (Escape) takes to fade everything out. The default is **2.5 s** with a **Linear** curve; there is a curve menu beside it. Press Stop a second time while things are fading to cut them at once. Set it to `0` for an instant stop.

A Stop [control](../control/control-components.md) uses this fade too, unless you give it its own fade time.

## Fading a playing cue

To change a playing cue's level, pan, rate, pitch, opacity or routing over time, use a **Fade** control on another cue. See [Fades (control)](../control/fades.md). Control fades move in a straight line; the fade curves above apply only to the cue's own fade in and fade out.

## De-click

Separately from artistic fades, Cue2 applies a very short ramp after each start, seek and resume, so a file that starts mid-waveform does not click. The default is **8 ms** and you can set **0–50 ms** in **Settings → Audio → Declick ramp**.

## Level meters

With **Settings → Audio → Level meters** on (the default), a thin level meter is drawn in the progress row of each playing audio file, video with audio, and audio input in the active cues area.

## Related

- [Audio cues](./audio-components.md)
- [Timeline, nodes & loops](./timeline.md)
- [Playback preferences](./playback-preferences.md)
- [Technical: mixing](./technical-mixing.md)
