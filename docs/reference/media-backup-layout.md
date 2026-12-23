---
sidebar_label: Media backup layout
title: Media backup layout
cue2_version: v0.2.0:Heaviside
description: How media backup lays out files in the show folder.
---

# Media backup layout

With **Backup media** on (Settings → General), Cue2 copies every file your cues use into folders next to the showfile:

```text
MyShow/
  MyShow.c2
  MyShow.c2.bak     previous save
  Audio/
  Video/
  Images/
  Backups/          autosave history
  Waveforms/        waveform cache
```

- Cues are pointed at the copy with a show-relative path such as `Audio/door.wav`, so the whole folder can be moved to another computer.
- Copies run in the background; progress shows in the footer. A cue keeps playing its original file until its copy has fully finished.
- If two different files have the same name, the second is saved as `door_1.wav`, then `door_2.wav`, and so on.
- A file that is already in the show folder with **identical content** is reused rather than copied again.
- Files that are already inside the show folder are not copied.

**File → Show Files** has **Copy Media into Show Folder** (run the copy now), **Check File Presence** and **Open Show Folder**.

## Related

- [Portable show folder tutorial](../tutorials/media-backup.md)
- [Sessions](../fundamentals/sessions.md)
