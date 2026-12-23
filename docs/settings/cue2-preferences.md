---
sidebar_label: Cue2 Preferences
title: Cue2 Preferences
cue2_version: v0.2.0:Heaviside
description: Settings that belong to you on this computer - startup, language, UI scaling, autosave, undo and logs.
---

# Cue2 Preferences

**Settings → Cue2 Preferences.** These belong to **you on this computer**, not to the show. They are kept when you open another show, they are not in the showfile, and they can't be undone.

Under Cue2 Preferences are three more pages: [Theme](./theme.md), **Input Map** (see [Keyboard shortcuts](../getting-started/keyboard-shortcuts.md)) and [Updates](./updates.md).

<!-- IMAGE: settings/cue2-preferences.png
     Caption: Settings → Cue2 Preferences.
     TODO: capture (see docs/meta/image-checklist.md, SET-PREF-01)
-->

| Preference | Default | What it does |
|------------|---------|--------------|
| **Startup** | Open last showfile | What Cue2 opens when you start it without a file: **Open last showfile** or **New showfile**. |
| **Language** | English | Interface language: English, Te reo Māori, Español, Deutsch, Русский, 日本語, العربية or हिन्दी. Changes straight away. |
| **UI Scaling** | 100 % | Size of the whole interface, 25–400 %. Applies when you press Enter or let go of the slider. |
| **Autosave Interval** | 5 min | Minutes between automatic saves. 0 turns autosave off. See [Sessions](../fundamentals/sessions.md#autosave-and-backups). |
| **Backup Depth** | 3 | How many earlier autosaves to keep in the show's `Backups` folder. |
| **Undo Depth** | 50 | How many undo steps to keep (4–200). |
| **Log Session Depth** | 5 | How many session log files to keep on disk (1–50), including the current one. The Log window only shows the current session. |
| **Reset User Data** | | Resets everything stored for you: language, startup, autosave, shortcuts, recent files, window layout and so on. Your show files are not touched. |

Translations other than English may be incomplete.

## Where preferences are stored

Cue2 keeps preferences, logs and your [cue library](../fundamentals/library.md) in its user-data folder:

| System | Folder |
|--------|--------|
| Windows | `%APPDATA%\Techmop\Cue2` |
| macOS | `~/Library/Application Support/Techmop/Cue2` |
| Linux | `~/.local/share/Techmop/Cue2` |

:::note Moved in 0.2
**UI scaling** used to be in General settings. It is now a personal preference on this page.
:::

## Related

- [Theme](./theme.md)
- [Updates](./updates.md)
- [Keyboard shortcuts](../getting-started/keyboard-shortcuts.md)
