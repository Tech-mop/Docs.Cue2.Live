---
sidebar_label: Inspector
title: The inspector
cue2_version: v0.2.0:Heaviside
description: The Shell inspector and the inspector tabs - Library, Timeline, Audio, Visual, Text, Connection and Control.
---

# The inspector

The inspector edits the selected cue. It has two parts:

- the **Shell inspector** on the left, for the settings every cue has (number, name, waits, triggers…),
- the **inspector tabs** on the right, one for each kind of content.

The inspector is hidden in [Show Mode](./show-mode.md).

<!-- IMAGE: fundamentals/inspector-tabs.png
     Caption: Shell inspector and inspector tabs on a multi-component cue.
     Shot: Shell inspector visible with other tabs populated.
-->
![Inspector tabs](/img/docs/fundamentals/inspector-tabs.png)

## Shell inspector

Shows the cue's id (and its parent's, if it is in a group), then:

| Field | Meaning |
|-------|---------|
| **Number** | Cue number, up to 5 characters. Does not need to be unique. |
| **Name** | Cue name. |
| **Colour** | Colour strip in the list, on board buttons and in active cues. |
| **Pre-wait** | Delay between GO and the cue's content starting. |
| **Duration** | Total length, including children, pre-wait, content and post-wait. Read only. |
| **Post-wait** | Delay before the next cue when using auto-continue or auto-follow. |
| **Continue** | **None**, **Auto-continue** or **Auto-follow**. See [Cue sequences](./cue-sequences.md). |
| **Armed** | Untick to disarm: GO skips the cue's content and moves on. |
| **Skip if disarmed** | When disarmed, GO on the cue before jumps over this cue to the next one instead of stopping on it. |
| **Only one active instance** | A new GO hard-stops the cue's previous copy first. Off by default, so a cue can play over itself. |
| **Solo** | **Off**, **Stop all** or **Stop current list**. See [Cues](./cues.md#solo). |
| **Delete Cue** | Deletes the cue and its children. |
| **Triggers** | Hotkey, Clock, MIDI, OSC and Timecode. See [Triggers](./triggers.md). |
| **Notes** and **Memo** | Free-text notes, shown in the GO header when the cue is on standby. Tick **Memo** to show the notes in the cuelist row instead of the number, name and time fields (handy for script notes between cues). |

## Inspector tabs

| Tab | What it edits |
|-----|---------------|
| **Library** | Save the cue to, or insert cues from, your personal [cue library](./library.md). |
| **Timeline** | The cue, its components and its children drawn on a time axis. See [below](#timeline-tab). |
| **Audio** | The cue's [audio](../audio/audio-components.md) from a file or [live input](../audio/audio-input.md). |
| **Visual** | The cue's [video or still image](../video/video-components.md). |
| **Text** | The cue's [text](../video/text-overlays.md) (titles, captions, surtitles). |
| **Connection** | Messages and clocks the cue drives: [OSC send](../control/osc-send.md), [MIDI output](../control/midi-output.md) and [timecode](../control/timecode-control.md). |
| **Control** | [Control actions](../control/control-components.md) on other cues: GO, Pause, Stop, Resume, Start Now, Devamp, Fade, Seek and Translate Layer. |

A small **dot** on a tab means the cue has content there. When you select a cue, the inspector switches to a tab that has content, unless you are on **Library** or **Timeline**, which stay put. You can drag tabs to change their order.

## Timeline tab

The **Timeline** tab draws the selected cue on a time axis: its pre-wait, each component, and every child cue with its own pre-wait, as bars. Audio and video bars show their timeline regions at their real playing length, with repeat counts.

| Control | What it does |
|---------|--------------|
| **⏮** | Move the playhead to 0. |
| **▶** | Play the cue from the playhead (seeking into the cue). |
| Playhead time | Click the ruler or an empty part of a track to set it. ←/→ nudge 0.1 s, Shift+←/→ nudge 1 s. |
| **Fit**, **−**, **+**, slider | Zoom. Fit shows the whole cue; you can zoom in to a 50 ms window. **Ctrl+scroll** zooms at the pointer. |

With **Settings → General → Timeline waveforms** on, audio waveforms are drawn inside the bars.

<!-- IMAGE: fundamentals/timeline-inspector.png
     Caption: Timeline tab showing a group with audio and video children.
     TODO: capture (see docs/meta/image-checklist.md, FUN-TL-01)
-->

## Editing rules

- Every change is recorded for [undo](./undo-redo.md). Typing in a field or dragging a value counts as one step.
- Most level, pan, rate, opacity and layout changes reach a cue that is already playing, so you can adjust during tech.
- With **Multi-edit cues** on (Settings → General), changes apply to every selected cue that has the same field or component.

## Previews

The Visual and Text tabs show a small preview. It never affects the house outputs. Lower its quality with **Settings → Video/Image → Preview quality** if the editing computer is struggling.

## Related

- [Cues](./cues.md)
- [Triggers](./triggers.md)
- [Main window](./main-window.md)
