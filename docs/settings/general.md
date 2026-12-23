---
sidebar_label: General
title: General settings
cue2_version: v0.2.0:Heaviside
description: GO button and cuelist size, stop fade, Double Go Protection, preload, media backup and editing options.
---

# General settings

**Settings → General.** These are saved with the show.

<!-- IMAGE: settings/general.png
     Caption: Settings → General.
     TODO: capture (see docs/meta/image-checklist.md, SET-GEN-01)
-->

## Interface

| Setting | Default | What it does |
|---------|---------|--------------|
| **Go Button Scale** | Full | **Full** shows the full GO header with notes. **Half Go** is smaller and hides the notes. **No Go** hides the GO header altogether. |
| **Cue List Scale** | 1 | Row height and text size in the cuelist only: 0.85, 1 or 1.25. Use [UI Scaling](./cue2-preferences.md) to scale the whole window. |

## Playback

| Setting | Default | What it does |
|---------|---------|--------------|
| **Stop Fade Out** | 2.5 s, Linear | How long cues fade when you press Stop, and the fade curve (Linear, S-Curve, Exponential or Logarithmic). A second Stop during the fade cuts immediately. `0` = instant stop. Solo uses this fade too. |
| **Double Go Protection** | 0 (off) | After each GO, ignore further GOs for this many seconds (up to 30). Stops a nervous double-tap firing two cues. Applies to the GO button, the GO shortcut, OSC GO and OSC cue triggers, but not to hotkey, clock, MIDI or timecode triggers or button boards. Control cues that GO other cues are not blocked. See [Playback & transport](../fundamentals/playback-transport.md#double-go-protection). |

## Media

| Setting | Default | What it does |
|---------|---------|--------------|
| **Preload standby cue** | Show mode only | Opens the media of the cue on standby before you press GO, hidden and silent, so it starts straight away. **Edit and show mode**: always. **Show mode only**: only in [Show Mode](../fundamentals/show-mode.md). **Off**: media opens when you press GO. Groups with more than 16 cues are not preloaded. |
| **Backup media** | On | Copies the media you use into `Audio`, `Video` and `Images` folders beside the showfile so the show folder is self-contained. See [Media backup](../tutorials/media-backup.md). |
| **Timeline waveforms** | On | Draws audio waveforms in the [Timeline tab](../fundamentals/inspector.md#timeline-tab). |

## Editing

| Setting | Default | What it does |
|---------|---------|--------------|
| **Multi-edit cues** | On | With several cues selected, edits in the Shell, Audio, Visual and Text inspectors apply to every selected cue that has that field. Off: only the last-clicked cue changes. |
| **Select new cues** | On | New cues (Create Cue or a media drop) become the selection. |

:::note Moved in 0.2
**UI scale** has moved to [Cue2 Preferences](./cue2-preferences.md), and **Show Mode** is now toggled from the View menu (see [Show Mode](../fundamentals/show-mode.md)).
:::

## Related

- [Playback & transport](../fundamentals/playback-transport.md)
- [Undo & redo](../fundamentals/undo-redo.md)
- [Media backup](../tutorials/media-backup.md)
