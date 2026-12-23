---
sidebar_label: Importing media
title: Importing media
cue2_version: v0.2.0:Heaviside
description: Drag and drop files and folders to make cues, and choose where they go.
---

# Importing media

The quickest way to build a show is to drag media files from your file browser into Cue2. Each supported file becomes a cue with the right component already set up:

| File | Cue made |
|------|----------|
| Audio file | Audio cue |
| Video file | Video cue (using its sound if it has any) |
| Still image | Video cue that holds the picture |

New cues take their settings from [Cue Defaults](../settings/cue-defaults.md) and the [component defaults](../settings/component-defaults.md).

## Dropping onto the cuelist

Drag files onto the cuelist. Drop on a cue to place the new cues next to it, or on empty space to add them at the end of the list (or after the current selection).

A **File Dropped** window opens before anything is created. It shows the drop location and offers choices:

**Insert Position** (when you dropped on a cue):

- **Above target cue**
- **Below target cue** (default)
- **As child of target cue**

**Multiple Files Action** (when you dropped more than one file):

- **Create separate cue for each file** (recommended)
- **Wrap all files inside one new Group cue**
- **Create each file as child of its own parent cue**
- **Preserve folder tree as groups** (only when you dropped folders)

Press **Create Cues** to import, or **Cancel**.

<!-- IMAGE: fundamentals/file-drop-popup.png
     Caption: File Dropped window after dropping a folder of sound effects.
     TODO: capture (see docs/meta/image-checklist.md, FUN-IMP-01)
-->

## Dropping folders

You can drop whole folders. Cue2 looks through the folder and every folder inside it, and imports every supported media file. Hidden files and folders (names starting with a dot, or marked hidden) are skipped.

With **Preserve folder tree as groups**, each folder becomes a group cue named after the folder, with its files (and sub-folders) inside. This keeps a sound designer's folder layout in the cuelist.

Cue2 reads dropped folders in the background, so even a big import does not freeze the window; a progress message shows how many files have been found. If a drop contains 50 or more files, the window warns you that creating that many cues may take a moment. One drop can add at most 2,000 files, and folders nested more than 32 levels deep are not searched; if either limit is reached, the window says that only the first files are included.

## Dropping onto a button board

Drop files onto a [button board](./button-boards.md) to put a new cue in each free cell. Drop a single file on an occupied cell to replace that cue's media, or place it in the next free cell.

## Dropping onto the inspector

Drop a file onto the **URL** field in the Audio or Visual inspector to replace that cue's file without making a new cue.

## Files Cue2 can't read

If a dropped file can't be opened (for example it is missing, damaged, or its name or path is too long for the system), Cue2 logs `Could not read "…": … Cue2 did not add this file.` and removes that media again. A new cue that has nothing else is removed too. Files whose names contain `%`, `#` or `?` are fine.

## Subtitles next to video files

If a subtitle file sits next to a video with the same base name (for example `scene.srt` or `scene.en.vtt`), Cue2 finds it and offers it as a caption track. See [Subtitles](../video/subtitles.md).

## Media backup

With **Settings → General → Backup media** on (the default once the show is saved), imported files are copied into `Audio`, `Video` and `Images` folders beside the showfile. See [Media backup](../tutorials/media-backup.md).

## Not allowed in Show Mode

Dropping media is blocked in [Show Mode](./show-mode.md).

## Related

- [Cuelists](./cuelist.md)
- [Groups](./groups.md)
- [Audio cues](../audio/audio-components.md)
- [Video cues](../video/video-components.md)
