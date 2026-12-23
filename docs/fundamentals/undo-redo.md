---
sidebar_label: Undo & redo
title: Undo and redo
cue2_version: v0.2.0:Heaviside
description: Scoped document history in Cue2.
---

# Undo and redo

Cue2 records **document** edits with a scoped memento system. Playback is never on the stack.

## Shortcuts

| Action | Default |
|--------|---------|
| Undo | Ctrl+Z |
| Redo | Ctrl+Shift+Z |

Depth defaults to **50** steps. Change it in **Settings → Cue2 Preferences → Undo Depth** (4–200).

## Scopes

| Scope | Captures | Typical UI refresh |
|-------|----------|--------------------|
| **Cue** | One cue’s serialised data (waveforms stripped) | Shell + inspectors for that cue |
| **Cuelist** | Structure (order, groups, create/delete) | Full shell rebuild; may stop all |
| **Settings** | Only the settings **keys** you changed | Settings panels that care about those keys |

### Settings keys (examples)

`GoScale`, `CueListScale`, `WaveformResolution`, `StopFadeDuration`, `StopFadeCurve`, `MediaBackupEnabled`, `MultiEditEnabled`, `SelectNewCues`, `PreloadStandbyMode`, `ShowMode`, `ShowTimelineWaveforms`, video and audio playback prefs, `ShowPlaybackMeters`, `CueDefaults`, `AudioDefaults`, `VideoDefaults`, `TextDefaults`, `OscInputMap`, `MidiInputMap`, `AudioPatch` + `AudioDevices`, audio input patches, `Timecode`, `Displays`, …

Empty key lists are refused. Full snapshot requires an explicit full-snapshot key when intentional.

## Coalescing

Typing a name or dragging a fader records **one** undo step for the gesture: the first change opens a coalesce session; further events with the same key are ignored until focus exit / mouse-up ends the session.

## Selection

Selection changes are recorded as their own light-weight undo steps, so Undo after a mis-click puts the selection back. Moving the playhead with GO is not recorded.

## Workspace tabs

Adding, renaming, closing and switching cuelist and button-board tabs, and moving cues between them, are cuelist-scope steps.

## What is not tracked

- GO / stop / pause / seek / active instances  
- Everything in Cue2 Preferences: keyboard Input Map, language, theme, UI scale  
- Pure view state (zoom/pan of editors when not part of show data)

## Related

- [Sessions](./sessions.md)
- [Cue2 Preferences](../settings/cue2-preferences.md)
