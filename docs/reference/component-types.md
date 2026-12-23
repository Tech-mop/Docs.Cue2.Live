---
sidebar_label: Component types
title: Component types
cue2_version: v0.2.0:Heaviside
description: Every kind of component a cue can hold, at a glance.
---

# Component types

| Component | Inspector tab | Plays media | Needs a target layer | Uses audio outputs | Talks to other equipment |
|-----------|---------------|-------------|----------------------|--------------------|--------------------------|
| [Audio (file)](../audio/audio-components.md) | Audio | Yes | No | Yes | No |
| [Audio input](../audio/audio-input.md) | Audio | Live input | No | Yes | No |
| [Video / image](../video/video-components.md) | Visual | Yes | Yes | If the video has sound | No |
| [Text](../video/text-overlays.md) | Text | Text | Yes | No | No |
| [Control](../control/control-components.md) | Control | No | Only Translate Layer | No | No |
| [OSC send](../control/osc-send.md) | Connection | No | No | No | OSC out |
| [MIDI output](../control/midi-output.md) | Connection | No | No | No | MIDI out |
| [Timecode control](../control/timecode-control.md) | Connection | No | No | LTC outputs only | Timecode out |

A cue can mix any of these. It holds at most one audio component (file **or** input), one video and one text component, and any number of control and connection components.
