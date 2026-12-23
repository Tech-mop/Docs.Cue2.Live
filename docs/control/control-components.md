---
sidebar_label: Control components
title: Control components
cue2_version: v0.2.0:Heaviside
description: Make a cue GO, pause, stop, resume, start now, devamp, fade, seek or move a layer.
---

# Control components

A **control component** acts on another cue (its **target**) when its own cue runs. Use control cues to stop the preshow music, fade out a sound effect at a given moment, or start a second sequence.

<!-- IMAGE: control/control-cues.png
     Caption: Control inspector with a Fade and a Stop control.
     TODO: capture (see docs/meta/image-checklist.md, CTL-CMP-01)
-->

## Adding a control

1. Select the cue that should do the controlling.
2. Open the **Control** inspector tab.
3. Under **Add control:** press the action you want. A card is added for it.
4. Set the target (see below) and the action's options.

If the cue had no name, the first control names it for you, e.g. `Stop Cue: Preshow music`.

## Actions

| Action | What it does to the target |
|--------|----------------------------|
| **GO** | Starts the target and its sequence. Optional **Fade** time fades the target in. Disarmed targets are skipped. |
| **Pause** | Pauses every playing copy of the target. |
| **Stop** | Stops every playing copy. **Fade** sets the fade-out; by default it uses the session Stop fade. `0` stops instantly. |
| **Resume** | Resumes every paused copy. |
| **Start Now** | Skips the target's remaining pre-wait (or the wait before a continue) and starts it now. |
| **Devamp** | Lets a looping target leave its loop. See [Devamp](./devamp.md). |
| **Fade** | Fades one property on the playing target. See [Fades](./fades.md). |
| **Seek** | Jumps playing audio or video. See [Seek](./seek.md). |
| **Translate Layer** | Moves or resizes a canvas layer (the target is a layer, not a cue). See [Translate Layer](./layer-translate.md). |

A control cue's GO is never blocked by [Double Go Protection](../settings/general.md#playback). Controls that target a cue that isn't playing do nothing (Devamp and Seek log a warning).

## The control card

| Part | What it does |
|------|--------------|
| **#1, #2…** | Order the controls run in. **↑** / **↓** move a control earlier or later. |
| Pick target | Press and hold, move the pointer over a cue in the cuelist, and release to make it the target. |
| **ID** | Target cue id. |
| **No** | Target cue number. Typing a number finds the cue. |
| **Name** | The target's name, for checking. |
| Clear target | Removes the target. |
| **Fade** | Fade time, for actions that use one. |
| Delete | Removes the control. |

Only a **Fade** control can target its own cue. Other actions refuse their own cue with **Cannot target self**.

## Related

- [Control cues tutorial](../tutorials/control-cues.md)
- [Playback & transport](../fundamentals/playback-transport.md)
