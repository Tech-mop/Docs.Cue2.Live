---
sidebar_label: Fades
title: Fade controls
cue2_version: v0.2.0:Heaviside
description: Fade a property on a playing cue - volume, opacity, pan, routing, play rate or pitch.
---

# Fade controls

A **Fade** control changes one property of a **playing** target cue over time. To fade two things at once (say volume and opacity), add two Fade controls.

<!-- IMAGE: control/fade-control.gif
     Caption: Adding a Fade control, picking a target and setting a volume fade.
     TODO: capture (see docs/meta/image-checklist.md, CTL-FADE-01)
-->

## Settings

| Setting | What it does |
|---------|--------------|
| **Fade** | Fade time. Default 1 s. `0` jumps straight to the new value. |
| **Mode** | **Absolute**: fade to the value you type. **Relative**: change by that amount from where it is now. |
| **Property** | What to fade (see below). Only properties the target cue actually has are offered; otherwise you see **No valid fadable properties**. |

## Properties

| Property | Absolute value | Relative value | Applies to |
|----------|----------------|----------------|------------|
| **Volume** | −60 to 0 dB | ± dB | Audio cues and video sound (when **Use audio** is on) |
| **Opacity** | 0–100 % | ± % | Video and images (not text) |
| **Pan** | `C`, `L50`, `R100`… | ± pan | Stereo audio files and stereo video sound |
| **Routing Matrix** | Click cells and set their target level | ± dB | Audio and video sound |
| **Play Rate** | 0.1–8 | × multiplier | Audio from a file |
| **Pitch** | −2400 to +2400 cents | ± cents | Audio from a file |

For a **Routing Matrix** fade, select one or more cells and set the level each should reach.

Control fades are always linear. If two fades act on the same property of the same cue at once, the newest one takes over.

## Related

- [Levels, pan & fades](../audio/levels-and-fades.md)
- [Cue routing matrix](../audio/routing-matrix.md)
- [Control components](./control-components.md)
