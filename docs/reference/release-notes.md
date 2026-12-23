---
sidebar_label: Release notes
title: Release notes – v0.2.0 Heaviside
cue2_version: v0.2.0:Heaviside
description: What is new in Cue2 0.2 (Heaviside), and what to check when you move a show from 0.1.
---

# Release notes – v0.2.0 Heaviside

Cue2 **0.2** has the codename **Heaviside**. The stable release is **0.2.0** (24 December 2026), which is the same as the second release candidate, 0.2.0-rc.2. These docs describe 0.2.0. The full list of changes is in the `CHANGELOG.md` file in the Cue2 repository.

## What's new

### Workspace
- **Several cuelists** as tabs, and **[button boards](../fundamentals/button-boards.md)**: grids of big buttons for sound effects and spot cues. Drag cues between tabs.
- **[Show Mode](../fundamentals/show-mode.md)** locks editing for the performance.
- **Solo** on any cue stops everything else (or everything in its list) when it starts. See [Cues](../fundamentals/cues.md#solo).
- **[Importing media](../fundamentals/importing-media.md)**: drop whole folders, optionally keeping the folder structure as groups.
- **Preload standby cue** opens the next cue's media before GO for an instant start.
- **[Themes](../settings/theme.md)**: Cue2 (Default), Dark, Light and Neon, or your own.
- **[Updates](../settings/updates.md)** can be checked, downloaded and installed from inside Cue2.

### Audio
- **[Audio input cues](../audio/audio-input.md)**: live microphones and line inputs through the same routing as file cues.
- **[Timeline](../audio/timeline.md)** with nodes for volume, play rate and pitch, loop regions and vamps.
- **Play rate** (0.1–8×) with optional **Keep Pitch**, and **pitch** shift in cents.
- **Fade curves**: Linear, S-Curve, Exponential and Logarithmic on every fade, and on the session Stop fade.
- **Level meters** on playing cues.
- Output patches up to **64 channels**.

### Video
- Play rate and timeline on video cues.
- **Hardware decode** on the graphics card (Settings → Video/Image), with automatic fallback to the CPU.
- Smoother 4K and multi-video playback, faster first video start.
- Outputs close when a display is unplugged and come back when it returns.

### Control and connections
- **[Devamp](../control/devamp.md)** control to release a loop.
- **Fade** controls can now fade play rate and pitch. The newest fade on a property wins.
- **[Timecode](../settings/timecode.md)**: MTC, LTC and OSC in and out, internal clocks, [timecode triggers](../fundamentals/triggers.md#timecode) and [timecode control](../control/timecode-control.md) cues.

### Safety
- **Safe saving**: the show is written to a temporary file first; the previous version is kept as `.c2.bak`.
- **Startup error** dialog if FFmpeg, audio (SDL) or MIDI can't load, with **Continue** or **Restart**.
- OSC GO commands and OSC triggers obey Double Go Protection; control cues that GO another cue always fire.

### Fixes since the first release candidate

- **Solo** waits until the new cue's media has opened before it stops the other cues, so there is no silent gap.
- While you type in a text field, shortcuts that clash with text editing (**Copy**, **Paste**, **Cut**, **Select All**, **Duplicate**, **Undo**, **Redo**) no longer also act on the show.
- Media files Cue2 can't open are reported in the log and not kept on the cue, instead of failing silently. Names containing `%`, `#` or `?` now open correctly.
- Audio and video **Select File** dialogs open in the folder of the current file, or the last media folder you used.
- Folder drops are read in the background, so big imports no longer freeze the window. One drop adds up to 2,000 files.
- Group cues update their length once their children's media has been read.
- Files with more than 8 audio channels skip the waveform with a warning instead of an error. A cue with no waveform shows a blank timeline instead of the previous cue's waveform.
- The Library and Timeline tabs scroll when the inspector is small, instead of clipping.
- Intel Macs get a clear **Unsupported hardware** message at startup. Restart from the startup error dialog goes through the normal quit steps and reopens the same show.
- Lower processor use while the window is idle.
- The footer clock shows seconds instead of hundredths.

## Upgrading from 0.1

- **Your 0.1 shows open in 0.2** without conversion. A 0.1 show opens as a single cuelist tab. A show saved in 0.2 can still be opened in 0.1, but 0.1 only sees the **first** cuelist and ignores 0.2 features, so keep a copy of the 0.1 file if you might need to go back.
- **UI scaling** moved from General settings to [Cue2 Preferences](../settings/cue2-preferences.md).
- The **Video** inspector tab is now called **Visual**.
- The Visual inspector's **Scale / Offset** row has gone. Use **Expand** and **Stretch**.
- The audio and video "waveform" sections are now called **Timeline**.
- Nesting is limited to **256** levels.
- HD and 4K video now follow the file's colour space, so pictures may look slightly different from 0.1. Check your video on the real projector.
- Media backup now names clashing files `door.wav`, `door_1.wav`… instead of reusing a file with the same name.
- Some screenshots in these docs still show 0.1 and are being updated.

## Related

- [Versioning](../project/versioning.md)
- [Install](../getting-started/install.md)
