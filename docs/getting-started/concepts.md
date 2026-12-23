---
sidebar_label: Concepts
title: Concepts in five minutes
cue2_version: v0.2.0:Heaviside
description: Sessions, cue shells, components, playhead, and GO.
---

# Concepts in five minutes

## Session and showfile

A **session** is the live show you edit and run. When you save, Cue2 writes a **`.c2` showfile** containing your cuelists and button boards, show settings (patches, canvas, OSC/MIDI maps, timecode, defaults), and references to media paths.

[Cue2 Preferences](../settings/cue2-preferences.md) (keyboard shortcuts, language, UI scaling, theme, autosave) stay on the computer under user data. They are **not** stored in the showfile and carry over from show to show.

## Cuelists and button boards

The **cuelist** is the ordered list of cues in the main window. You select cues here, GO the playhead, nest groups, and edit several cues at once. A show can have **several cuelists**, each in its own tab: for example the main show, preshow and a spare list for effects. See [Cuelist](../fundamentals/cuelist.md).

A **[button board](../fundamentals/button-boards.md)** is a tab that shows cues as a grid of big buttons, for sound effects and spot cues you fire out of order.

## Cue (shell)

A **cue** is a **shell** plus the **components** it holds. The shell is the container: identity, timing, armed state, and triggers. It is not itself a type such as audio or video. The cuelist shows shells; components live inside them.

What the shell defines:

| Field | Role |
|-------|------|
| **Number** | Operator-facing cue number (string; not the same as the internal id). Does not need to be unique. |
| **Name** | Label. Does not need to be unique. |
| **Colour** | UI colour in the list and active cue. Useful for visual grouping. |
| **Pre-wait** | Delay after GO before content starts |
| **Duration** | Content duration (derived from components / children when applicable) |
| **Post-wait** | Delay before the next cue when using Auto-continue or Auto-follow |
| **Continue** | None, Auto-continue or Auto-follow. See [Cue sequences](../fundamentals/cue-sequences.md) |
| **Armed** | When disarmed, GO does not trigger cue content |
| **Skip if disarmed** | When disarmed, the playhead skips this cue instead of standing on it |
| **Only one active instance** | A new GO stops the previous copy first |
| **Solo** | Stops other cues when this one starts |
| **Notes** | Operator notes |
| **Memo** | When enabled, the list row becomes a single notes field instead of the standard shell layout |

Each cue also has an internal numeric **id**. This is an immutable unique identifier assigned to the cue and can be referenced by OSC and control components to target that specific cue. The id is shown in the [Shell inspector](../fundamentals/inspector.md).

## Components

**Components** are the work the cue does: play audio, show video, send OSC, and so on. **One shell can hold multiple components** of different types. When a cue is triggered it runs those components according to the shell’s timing and armed state.

Mixed-type cues are supported, but it is best practice to keep one component type per shell for showfile clarity. Group related cues instead.

| Type | Purpose |
|------|---------|
| Audio | Play a sound file through an output patch or device |
| Audio input | Pass a live microphone or line input through |
| Video | Movie or still image on a target layer |
| Text | Text (titles, captions) on a target layer |
| OSC | Send a message on a named connection |
| MIDI output | Send Note/CC/Program on a MIDI port |
| Timecode | Play, pause or set a timecode clock |
| Control | GO, stop, fade, devamp or seek another cue, or move a layer |

See [Component types](../reference/component-types.md).

## Playhead and selection

- **Selection** is which cue(s) are highlighted for editing and for “selected” transport/OSC actions.
- The **playhead** is the cue that will receive a standard **GO** from the space bar / GO control (typically the selected standby cue in list order).

Exact playhead advancement after GO respects **armed** and **skip if disarmed**. See [Armed & status](../reference/armed-and-status.md).

## GO and active cues

**GO** starts the selected cue’s sequence: pre-wait → content → (optional) chain to the next sibling via Auto-continue or Auto-follow. Running instances appear in the **active cues** area so you can monitor and stop them.

## Edit mode and Show Mode

Normally you are in **edit mode**: everything can be changed. Switch to **[Show Mode](../fundamentals/show-mode.md)** (Ctrl+Shift+E / ⌘⇧E) for the performance: inspectors are hidden and the show can't be changed by accident.

## Grouping

Shells nest in parent/child relationships. Any shell can be reordered as a child of another shell. Triggering a parent also starts its children (and their children) when the parent’s content phase begins. If you GO a child, the playhead moves to its next sibling. If that child is the last in the group, the playhead walks out to the next cue after the parent.

Auto-continue and Auto-follow chain to the **next sibling at the same nesting level**. See [Groups](../fundamentals/groups.md).

## Diagram

```mermaid
flowchart LR
  GO[GO] --> Pre[Pre-wait]
  Pre --> Content[Components run]
  Content --> Mode{Continue}
  Mode -->|None| Done[Stop sequence]
  Mode -->|Auto-continue| ArmC[Arm next when content starts]
  Mode -->|Auto-follow| ArmF[Arm next when content ends]
  ArmC --> PostWait[This cue's post-wait]
  ArmF --> PostWait
  PostWait --> Next[Next cue starts]
```

## Related

- [Cues](../fundamentals/cues.md)
- [Groups](../fundamentals/groups.md)
- [Timing model](../fundamentals/timing.md)
- [Playback & transport](../fundamentals/playback-transport.md)
- [Zero to audio](../tutorials/zero-to-audio.md)
