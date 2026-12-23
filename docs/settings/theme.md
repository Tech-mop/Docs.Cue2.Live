---
sidebar_label: Theme
title: Theme
cue2_version: v0.2.0:Heaviside
description: Choose the interface theme and accent colours.
---

# Theme

**Settings → Cue2 Preferences → Theme.** The theme is a personal preference, not part of the show.

<!-- IMAGE: settings/theme.png
     Caption: Theme page with the theme menu and accent colours.
     TODO: capture (see docs/meta/image-checklist.md, SET-THM-01)
-->

| Setting | Default | What it does |
|---------|---------|--------------|
| **Theme** | Cue2 (Default) | **Cue2 (Default)**, **Dark**, **Light** or **Neon**, plus any themes you add. |
| **High colour** | Orange `#EB6F02` | Warm accent for playing cues, selection and related highlights. |
| **Low colour** | Teal `#03838F` | Cool accent for waits, routing and related highlights. |

Pick accent colours that stay readable in a dark booth. Each has a reset button.

## Adding your own theme

Themes are Godot Theme resources (`.tres`), made in the Godot editor.

1. Press **Add Theme** and choose the `.tres` file.
2. Select it in the **Theme** menu.

If the file is moved or deleted, the page shows **Theme file is missing.** Use the remove button beside the menu to take a theme off the list.

## Related

- [Cue2 Preferences](./cue2-preferences.md)
