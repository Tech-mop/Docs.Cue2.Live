---
sidebar_label: Showfile format
title: Showfile format
cue2_version: v0.2.0:Heaviside
description: What is inside a .c2 showfile, versioning, and the .bak file.
---

# Showfile format

A Cue2 show is saved as a **`.c2`** file: plain UTF-8 JSON. You don't need to edit it, but knowing the layout helps with troubleshooting and version control.

## Top-level keys

| Key | What it holds |
|-----|---------------|
| `formatVersion` | Showfile schema version. Still **1** in 0.2. |
| `appVersion` | Version of Cue2 that last saved it, e.g. `0.2.0`. |
| `appVersionFull` | The same with release status and codename. |
| `openedByAppVersion` | Only present if an older Cue2 opened a newer file without upgrading it. |
| `cuelists` | Every cuelist and button board, in tab order. |
| `cues` | A copy of the **first** cuelist in the 0.1 layout, so 0.1 can still open the file. |
| `settings` | All show settings (patches, canvas, connections, timecode, defaults…). |

Each entry in `cuelists` holds one tab and its cues. Button boards are marked `"Kind": "ButtonBoard"` and also store their `Name`, `Rows`, `Columns`, `ColumnWidths`, `RowHeights` and `Cells` (which cue sits in which button).

Waveform data is not stored in the showfile; it is cached in a `Waveforms` folder.

## Opening other versions

- **0.1 shows** (a single `cues` list) open as one cuelist tab.
- If a file has a **newer** `formatVersion` than this Cue2 knows, you are asked before it opens, and the version stamp is not rewritten.

## The .bak file

Cue2 writes each save to a temporary file and only replaces the show when that has fully finished. The previous version is kept beside it as **`MyShow.c2.bak`**. If a show won't open, the log tells you a `.bak` exists. Copy it to a new name ending in `.c2` and open that. Cue2 never restores a `.bak` by itself.

Autosave backups are separate; see [Sessions](../fundamentals/sessions.md#autosave-and-backups).

## Related

- [Sessions](../fundamentals/sessions.md)
- [Versioning](../project/versioning.md)
