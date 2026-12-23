---
sidebar_label: Cue library
title: Cue library
cue2_version: v0.2.0:Heaviside
description: Save cues you use often to a personal library and insert them into any show.
---

# Cue library

The **cue library** keeps cues you reuse from show to show: a standard preshow announcement, a "go to black" control cue, a test-tone check, an OSC cue that talks to your lighting desk. The library belongs to **you on this computer**, not to a show.

## Where to find it

Select any cue and open the **Library** inspector tab.

<!-- IMAGE: fundamentals/library-inspector.png
     Caption: Library inspector with folders, cues and details.
     TODO: capture (see docs/meta/image-checklist.md, FUN-LIB-01)
-->

## Saving a cue to the library

1. Select the cue in the cuelist.
2. In the Library tab, pick the folder to save into.
3. Press **Save to Library…**.
4. Give it a name and choose:
   - **Include nested children** to save a whole group with its children,
   - **Copy media into library** to store the cue's media files with it, so the entry still works on another show folder.
5. Press **Save**. If an entry with that name exists, you are asked whether to overwrite it.

## Inserting a library cue

1. Select the entry in the **Cues** list. Its details show underneath.
2. Choose **Insert**: **Below selection**, **End of list** or **As child of selection**.
3. Tick **Copy media into show** to copy the entry's packaged media into the current show folder (when media backup is on).
4. Press **Load**.

The inserted cue is a normal cue in your show. Changing it does not change the library entry.

## Organising

| Button | What it does |
|--------|--------------|
| **New Folder** | Makes a folder inside the selected folder. |
| **Rename** | Renames the selected entry or folder. |
| **Delete** | Deletes the selected entry or folder (with everything in it). This cannot be undone. |
| **Refresh** | Re-reads the library from disk. |
| **Reveal** | Opens the library folder in your file manager. |
| **Search…** | Filters the entries by name. |

## Library and shows

| | Library | Showfile |
|--|---------|----------|
| Belongs to | You, on this computer | The show |
| Moves with the show folder | No | Yes |
| Undo | No (deletes are permanent) | Yes |

The library lives in the Cue2 user-data folder (see [Cue2 Preferences](../settings/cue2-preferences.md)). Copy that folder to take your library to another computer.

## Related

- [Cues](./cues.md)
- [Sessions](./sessions.md)
