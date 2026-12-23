---
sidebar_label: Sessions & showfiles
title: Sessions and showfiles
cue2_version: v0.2.0:Heaviside
description: Creating, opening, saving, autosaving and moving Cue2 shows (.c2 files).
---

# Sessions and showfiles

A **session** is the show you have open. When you save it, Cue2 writes a **showfile** with the `.c2` extension. Cue2 has one show open at a time.

## New, open and save

| Action | Menu | Shortcut |
|--------|------|----------|
| New show | File → New Session | (unbound) |
| Open a show | File → Open… | Ctrl+O |
| Open a recent show | File → Open Recent | |
| Save | File → Save | Ctrl+S |
| Save under a new name or folder | File → Save As… | Ctrl+Shift+S |

You can also double-click a `.c2` file in your file browser. Only one copy of Cue2 runs at a time: if Cue2 is already open, the show is passed to the running copy.

A new show has one empty cuelist called **Cue List** and a **Default Patch** for audio. Saving a show that has never been saved opens **Save As**.

If you start a new show, open another, or quit with unsaved changes, Cue2 asks: **Save & close**, **Close** (discard changes) or **Cancel**.

**Settings → Cue2 Preferences → Startup** chooses whether Cue2 opens the last showfile (the default) or starts a new one.

## Safe saving

- Cue2 writes the show to a temporary file first and only swaps it in once it is fully on disk. A crash, power cut or full drive during a save cannot leave a broken showfile.
- The previous version is kept next to it as **`yourshow.c2.bak`**. If a showfile ever fails to open, the log points to the `.bak`; copy it to a name ending in `.c2` to open it.
- Edits made while a save is running stay marked as unsaved.
- If a **Save As** fails, the show keeps its old name and location.

## Autosave and backups

**Settings → Cue2 Preferences** controls autosave for every show on this computer:

| Setting | Default | Meaning |
|---------|---------|---------|
| **Autosave Interval** | 5 min | Minutes between autosaves. `0` turns autosave off. |
| **Backup Depth** | 3 | How many timestamped autosave copies to keep in the show's `Backups` folder. |

Autosave only runs when there are unsaved changes and the show has been saved at least once. It waits while cues are starting, so it never competes with a GO (it waits up to two minutes before saving anyway).

## Opening shows from other versions

Showfiles record the format and the Cue2 version that saved them.

- A show saved by another **0.2.x** release, or by **0.1**, opens straight away. The format has not changed, and 0.1 shows (which had a single cuelist) open as one cuelist tab.
- If the file uses a **different format**, a **Showfile Version Differs** window asks you to make a backup first. Choose **Attempt Open** or **Cancel**.

See [Showfile format](../reference/showfile-format.md).

## What is inside a showfile

- Every cuelist and button board, and every cue with its components
- Show settings: General, Audio, audio output and input patches, Video/Image, canvas, OSC and MIDI connections and input maps, timecode, and the cue defaults
- Show Mode on or off
- Paths to your media files (relative to the show folder when media backup is on)

**Not** in the showfile (saved per user on this computer, see [Cue2 Preferences](../settings/cue2-preferences.md)):

- Keyboard shortcuts (Input Map)
- Language, theme, UI scale
- Autosave and undo settings, recent files
- The cue [library](./library.md)

## Media and portability

With **Backup media** on (Settings → General, on by default), used audio, video and images are copied into `Audio`, `Video` and `Images` folders next to the showfile, and cues point at those copies. The show folder can then be moved as a unit.

| Tool | Where |
|------|-------|
| Turn backup on or off | Settings → General → Backup media |
| Copy now | File → Show Files → Copy Media into Show Folder |
| Check for missing files | File → Show Files → Check File Presence |
| Open the folder | File → Show Files → Open Show Folder |

See [Media backup](../tutorials/media-backup.md) and [Media backup layout](../reference/media-backup-layout.md).

## Moving a show to another computer

1. Turn on media backup and save, so all media is inside the show folder.
2. Copy the whole show folder.
3. Open the `.c2` on the other computer.
4. Check audio devices in your output and input patches, MIDI devices, timecode devices and the canvas screens. Device and display names differ between machines; the footer **Devices** button turns red if something is missing.

## Related

- [Undo & redo](./undo-redo.md)
- [Showfile format](../reference/showfile-format.md)
- [General settings](../settings/general.md)
