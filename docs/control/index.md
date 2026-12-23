---
sidebar_label: Overview
title: Control and connection cues
cue2_version: v0.2.0:Heaviside
description: Cues that control other cues, and cues that send OSC, MIDI or timecode.
---

# Control and connection cues

Not every cue plays media. These components let a cue **act on other cues** or **talk to other equipment**.

| Page | Tab | What it does |
|------|-----|--------------|
| [Control components](./control-components.md) | Control | GO, Pause, Stop, Resume and Start Now another cue |
| [Fades](./fades.md) | Control | Fade volume, opacity, pan, routing, play rate or pitch on a playing cue |
| [Devamp](./devamp.md) | Control | Let a looping cue finish its loop and carry on |
| [Seek](./seek.md) | Control | Jump playing audio or video to a time |
| [Translate Layer](./layer-translate.md) | Control | Move or resize a canvas layer |
| [OSC send](./osc-send.md) | Connection | Send an OSC message |
| [MIDI output](./midi-output.md) | Connection | Send a MIDI note, CC or program change |
| [Timecode control](./timecode-control.md) | Connection | Play, pause, set or offset a timecode clock |

A cue can hold any number of these, alongside audio, video or text.

## Related

- [Control cues tutorial](../tutorials/control-cues.md)
- [Cues](../fundamentals/cues.md)
