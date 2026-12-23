---
sidebar_label: Show Mode
title: Show Mode and Edit Mode
cue2_version: v0.2.0:Heaviside
description: Lock the show for performance with Show Mode, and what it changes.
---

# Show Mode and Edit Mode

Cue2 has two modes:

- **Edit Mode** (the default) for building and changing the show.
- **Show Mode** for running it. Editing is locked so nothing changes by accident during a performance.

## Switching modes

- The **Show Mode** switch in the title bar.
- **View → Show Mode**.
- **Ctrl+Shift+E** (**⌘+Shift+E** on macOS) toggles between the two.
- The `ShowMode` and `EditMode` actions in the [OSC](../networking/osc-input-map.md) and [MIDI](../networking/midi-input-map.md) input maps go straight to one mode. Factory OSC addresses are `/ShowMode` and `/EditMode`.

The mode is saved with the show.

## What Show Mode changes

| | Edit Mode | Show Mode |
|-|-----------|-----------|
| Inspectors | Shown | Hidden |
| Editing cue numbers, names, waits | Yes | No |
| Adding, deleting, moving, grouping cues | Yes | No (Copy still works) |
| Dropping media onto the cuelist or a board | Yes | No |
| GO, Stop, Pause, Resume, triggers | Yes | Yes |
| Selecting cues and moving the playhead | Yes | Yes |
| Button board cells | Use the small play button | Click anywhere on a cell to GO it |
| [Preload standby cue](../settings/general.md#media) on **Show mode only** | Off | On |
| Installing a downloaded update | Allowed | Blocked until you leave Show Mode |

Show settings, such as patches and the canvas, can still be changed in the Settings window.

## Related

- [Main window](./main-window.md)
- [Button boards](./button-boards.md)
- [Playback & transport](./playback-transport.md)
