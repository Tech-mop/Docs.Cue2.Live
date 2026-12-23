---
sidebar_label: Overview
title: Settings
cue2_version: v0.2.0:Heaviside
description: The Settings window - show settings, Cue2 Preferences, and storing or recalling settings files.
---

# Settings

Open **View → Settings…** to open the Settings window. Pick a page from the tree on the left.

<!-- IMAGE: settings/settings-tree.png
     Caption: Settings window with navigation tree.
-->
![Settings window](/img/docs/settings/settings-tree.png)

## Show settings and Cue2 Preferences

| | Show settings | Cue2 Preferences |
|--|---------------|------------------|
| Saved | In the showfile (`.c2`) | For you, on this computer |
| Undo | Yes | No |
| Travels with the show | Yes | No |
| Examples | Output patches, canvas, OSC and MIDI maps, timecode, cue defaults | Language, UI scaling, autosave, theme, keyboard shortcuts, updates |

A few switches are **runtime only** and are not saved anywhere: **Mute all outputs**, **Close all displays** and **Black out all layers**.

## Pages

| Page | What it covers |
|------|----------------|
| [General](./general.md) | GO button and cuelist size, stop fade, Double Go Protection, preload, media backup, multi-edit |
| [Audio](./audio.md) | Latency, declick, level meters, master volume and mute, output protection, open devices |
| ↳ [Audio Output Patch](./audio-output-patch.md) | Output patches and the patch matrix |
| ↳ [Audio Input](./audio-input.md) | Input patches for live input cues |
| [Video/Image](./video-output.md) | Disable output, blackout, background, decode and preview quality, vsync |
| ↳ [Canvas Editor](./canvas-editor.md) | Displays, screens and layers |
| [Connections](./connections-and-maps.md) | OSC connections, OSC listener and input map, MIDI and MIDI input map |
| ↳ [Timecode](./timecode.md) | Timecode inputs, outputs and clocks |
| [Cue Defaults](./cue-defaults.md) | Starting values for new cues |
| ↳ [Audio, Video and Text Defaults](./component-defaults.md) | Starting values for new components |
| [Cue2 Preferences](./cue2-preferences.md) | Startup, language, UI scaling, autosave, undo depth, logs |
| ↳ [Theme](./theme.md) | Colour theme and accent colours |
| ↳ Input Map | Keyboard shortcuts. See [Keyboard shortcuts](../getting-started/keyboard-shortcuts.md). |
| ↳ [Updates](./updates.md) | Checking for and installing new versions |

Most settings have a **reset** button that returns it to the default.

## Store and Recall settings

The top of the Settings window has **Store / Recall Settings**. Use it to copy your standard setup (output patches, OSC connections, defaults…) from one show to another.

1. Choose which categories to include from the category menu (default **All**).
2. **Store** saves those categories to a `.c2settings` file.
3. In another show, **Recall** loads the chosen categories from a `.c2settings` file. Recall can be undone.

## Related

- [Sessions](../fundamentals/sessions.md)
- [Showfile format](../reference/showfile-format.md)
