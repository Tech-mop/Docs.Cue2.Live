---
sidebar_label: Cues
title: Cues
cue2_version: v0.2.0:Heaviside
description: What a Cue2 cue is - the shell, its components, and the settings every cue shares.
---

# Cues

A **cue** in Cue2 is a **shell** that holds timing, identity and triggers, plus any number of **components**: the things that actually happen when the cue runs. One cue can play a sound, show a picture, put up a caption and send OSC to the lighting desk, all sharing the same GO, waits and triggers.

```text
Cue 12  "Storm sting"
├── Shell: pre-wait 0 · Auto-continue · armed · hotkey F5
├── Audio → output patch "FOH" · thunder.wav
├── OSC → /lx/go 12
└── Control → Fade opacity on cue 11
```

A cue with no components still works: use it as a marker, a script note or a sequence step with a wait.

## Shell settings

You edit these in the [Shell inspector](./inspector.md#shell-inspector).

| Setting | What it does |
|---------|--------------|
| **Number** | What operators call the cue. Up to 5 characters, letters allowed (`12`, `12.5`, `B3`). Numbers don't have to be unique, but remote commands that address cues by number (such as `/GoNum`) act on **every** cue with that number. |
| **Name** | Name shown in the list, header and active cues. |
| **Colour** | Colour strip on the row and board button. |
| **Pre-wait** | Delay from GO to content starting. |
| **Post-wait** | Delay before the next cue when Continue is Auto-continue or Auto-follow. |
| **Continue** | **None**, **Auto-continue** or **Auto-follow**. See [Cue sequences](./cue-sequences.md). |
| **Armed** | Disarmed cues do nothing on GO; the playhead moves on. |
| **Skip if disarmed** | A disarmed cue is skipped over when the playhead advances. |
| **Only one active instance** | A new GO hard-stops the previous copy of this cue. |
| **Solo** | Stops other cues when this one starts. See [Solo](#solo). |
| **Notes** / **Memo** | Operator notes; Memo shows them in the cuelist row. |

Internally every cue also has an **id**, a whole number that stays the same for the life of the show. Control cues and some remote commands use it.

New cues take their starting values from [Cue defaults](../settings/cue-defaults.md) and [Component defaults](../settings/component-defaults.md).

## Solo

**Solo** stops other playing cues when this cue starts, whether it was started by GO, a continue, a trigger, or as a child of a group. The other cues are stopped only once this cue's media has opened and it is starting, so there is no silent gap while a large file loads. Cues are stopped with the session **Stop fade** (Settings → General).

| Solo | Stops |
|------|-------|
| **Off** | Nothing (default). |
| **Stop all** | Every other playing cue. |
| **Stop current list** | Only other playing cues from the same cuelist or button board. |

The cue's own sequence and its parent group keep playing, and a cue preloaded on standby is not touched. Use Solo for a scene-change "clear everything and play this" cue.

## Creating cues

- **Edit → Create Cue** (Ctrl+N / Cmd+N) adds an empty cue below the selection.
- Drag media files from your file manager onto the cuelist or a button board. See [Importing media](./importing-media.md).
- **Paste** or **Duplicate** existing cues.
- Insert from the [cue library](./library.md).
- **Edit → Group Selected** (Ctrl+G) wraps the selected cues in a new group cue. See [Groups](./groups.md).

## Components

Add components from the inspector tabs. A cue has at most one audio component (a file **or** a live input), one visual and one text component, and as many connection and control components as you need.

| Component | Tab | Manual |
|-----------|-----|--------|
| Audio (file) | Audio | [Audio cues](../audio/audio-components.md) |
| Audio input (live mic or line) | Audio | [Audio input](../audio/audio-input.md) |
| Video or still image | Visual | [Video cues](../video/video-components.md) |
| Text | Text | [Text overlays](../video/text-overlays.md) |
| OSC send | Connection | [OSC send](../control/osc-send.md) |
| MIDI output | Connection | [MIDI output](../control/midi-output.md) |
| Timecode | Connection | [Timecode control](../control/timecode-control.md) |
| Control (GO, Stop, Fade, Seek…) | Control | [Control components](../control/control-components.md) |

## Related

- [Inspector](./inspector.md)
- [Triggers](./triggers.md)
- [Component types](../reference/component-types.md)
