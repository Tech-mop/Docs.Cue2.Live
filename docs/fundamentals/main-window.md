---
sidebar_label: Main window
title: The main window
cue2_version: v0.2.0:Heaviside
description: A tour of the Cue2 main window - title bar and menus, GO header, workspace tabs, inspector, active cues and footer.
---

# The main window

The main window is where you build and run a show. Everything for one show lives in this one window. Video output windows open separately on the screens you set up in the [Canvas editor](../settings/canvas-editor.md).

<!-- IMAGE: fundamentals/main-window-annotated.png
     Caption: Main Cue2 window with major regions labeled.
     Shot: Session with a few cues, two workspace tabs, inspector open, active cues visible.
-->
![Main window overview](/img/docs/fundamentals/main-window-annotated.png)

## Regions

| Region | What it is for |
|--------|----------------|
| **Title bar** | Menus, the **Show Mode** switch, Settings, About, and the window buttons. |
| **GO header** | The big **GO** button, the **standby cue** (the cue the next GO will start) with its notes, and any timecode clocks you chose to show. |
| **Workspace tabs** | One tab per **cuelist** or **button board**. The **+** tab adds another. See [Cuelist](./cuelist.md) and [Button boards](./button-boards.md). |
| **Cuelist** | The ordered list of cues on the current tab. |
| **Inspector** | Edits the selected cue. Hidden in Show Mode. See [Inspector](./inspector.md). |
| **Active cues** | Every cue that is waiting, playing or paused, with progress and controls. See [Playback & transport](./playback-transport.md). |
| **Footer** | Device and connection status, the last log line, cue count, background tasks, CPU and memory. |

## Title bar

| Item | What it does |
|------|--------------|
| **File** | New Session, Open…, Open Recent, Save, Save As…, Show Files (Copy Media into Show Folder, Check File Presence, Open Show Folder), Quit Cue2. |
| **Edit** | Undo, Redo, Cut, Copy, Paste, Duplicate, Delete, Select All, Group Selected, Create Cue. |
| **Playback** | GO, Stop All, Pause All, Resume All. |
| **View** | Settings…, Log…, Expand One Layer, Collapse One Layer, Expand / Collapse All, Fullscreen, Show Mode, Mute All Audio, Blackout Video, Close Displays. |
| **Help** | About Cue2…, Check for Updates…, Website…, Documentation…. |
| **Show Mode** switch | Locks editing for the performance. See [Show Mode](./show-mode.md). |
| **⚙ Settings** | Opens the [Settings](../settings/index.md) window. |

Menu items show their keyboard shortcut. See [Keyboard shortcuts](../getting-started/keyboard-shortcuts.md).

## GO header

- **GO** starts the standby cue (the selected cue). See [Playback & transport](./playback-transport.md).
- **Standby cue** shows the number and name of the cue that GO will start next, and **Notes** shows its notes, so the operator can read them before pressing GO.
- On the right, timecode clocks appear for any timecode input or output with **Hdr** ticked in [Settings → Timecode](../settings/timecode.md).

**Settings → General → GO Button Scale** changes the header: **Half Go** is smaller and hides the notes; **No Go** hides the header completely.

## Footer

| Item | Meaning |
|------|---------|
| **Devices** | Green when every audio device and video output the show uses is available, red if any is missing. Hover for the list. |
| **Connections** | Status of OSC send, OSC listen and MIDI. Green is ready, yellow is connecting, red is a problem, grey is turned off. Hover for details. |
| **Log** | The number of log messages and the latest one. Click to open the log. |
| **Progress bar** | Background work such as copying media into the show folder. |
| **Total cues** | How many cues the show has. |
| **CPU / MEM** | Cue2's own processor and memory use. |
| **Clock** | The computer's local time, to the second (`02:15:09 PM`). |

## Other windows

| Window | How to open | Purpose |
|--------|-------------|---------|
| Settings | View → Settings…, the gear button, or Ctrl+, | Show settings and Cue2 preferences |
| Log | View → Log…, the footer Log button, or Ctrl+/ | Messages from this session |
| About | Help → About Cue2… or the Cue2 title | Version, credits and licences |
| Video outputs | Opened by the [Canvas editor](../settings/canvas-editor.md) | The pictures on your projectors and screens |

## Related

- [Cuelist](./cuelist.md)
- [Inspector](./inspector.md)
- [Show Mode](./show-mode.md)
- [General settings](../settings/general.md)
