---
sidebar_label: Home
title: Live media playback and show control
cue2_version: v0.2.0:Heaviside
description: "Official Cue2 manual for cue-based audio, video, text, OSC and MIDI playback on Windows, macOS and Linux."
---

# Cue2 Documentation

Cue2 is free and open-source software for **cue-based playback of audio, video, text, and show control**. It is built for live performance, installations, and any workflow that needs reliable, low-latency triggering of media and network commands.

This manual covers **Cue2 0.2 (codename Heaviside)**. Each page shows an **Applies to** badge with the version it was checked against (currently **v0.2.0:Heaviside**). New in 0.2? Read the [release notes](./reference/release-notes.md).

## Start here

| If you want to… | Go to |
|-----------------|--------|
| See what's new in 0.2 | [Release notes](./reference/release-notes.md) |
| Install and open Cue2 for the first time | [Install & first launch](./getting-started/install.md) |
| Learn the core ideas in a few minutes | [Concepts](./getting-started/concepts.md) |
| Play your first audio file | [Zero to audio](./tutorials/zero-to-audio.md) |
| Put video on a display | [Zero to video](./tutorials/zero-to-video.md) |
| Understand cue timing and sequences | [Cue sequences](./fundamentals/cue-sequences.md) |
| Run sound effects from a grid of buttons | [Button boards](./fundamentals/button-boards.md) |
| Loop a section until the actor is ready | [Audio timeline](./audio/timeline.md) and [Devamp](./control/devamp.md) |
| Use a live microphone | [Audio input cues](./audio/audio-input.md) |
| Chase or send timecode | [Timecode](./settings/timecode.md) |
| Drive Cue2 over the network | [OSC command reference](./networking/osc-command-reference.md) |
| Lock the show for performance | [Show Mode](./fundamentals/show-mode.md) |

## How this manual is organised

```text
Getting started     → install, concepts, shortcuts, licensing
Tutorials           → short, hands-on procedures
Fundamentals        → workspace, cuelists, button boards, cues, timing, transport, Show Mode
Audio               → audio cues, timeline, live input, patches, routing, engine notes
Video & displays    → video and text cues, layers, canvas, decode/present
Control & components→ control, fades, devamp, OSC send, MIDI out, timecode
Networking          → OSC / MIDI listen, input maps, full command list
Settings            → show settings and Cue2 Preferences
Reference           → release notes, glossary, formats, FAQ
Project             → contributing, building, versioning
```

## Mental model

Cue2 organises a show as a **session** saved in a **`.c2` showfile**. Inside the session, one or more **cuelists** and **button boards** hold **cues** (shells). Each cue can carry one or more **components** (audio, video, text, OSC, MIDI, timecode, control) that run together when the cue is triggered.

```text
Show (.c2)
├── Cuelists and button boards (tabs)
│   └── Cue (shell: number, name, waits, continue, triggers…)
│       └── Components (audio, audio input, video, text, OSC, MIDI, timecode, control…)
├── Show settings (patches, canvas, OSC/MIDI maps, timecode, defaults…)
└── Cue2 Preferences (shortcuts, language, theme…) — stored per user, not in the showfile
```

## Platforms

Cue2 targets **Windows 10+**, **macOS**, and **Linux**, with media decode via **FFmpeg** and audio I/O via **SDL3**. See [System requirements](./getting-started/system-requirements.md).

## Version note

Cue2 is under active development. 0.2 is a pre-1.0 release: a lot of work has gone into making it reliable, but test your show thoroughly on the playback computer before you rely on it, and keep a backup of your show folder.

## Bug reports, feedback, and suggestions

Report bugs, share feedback, or suggest features through the [Cue2 GitHub issues](https://github.com/Tech-mop/Cue2/issues) tracker.

When filing a bug, attach the current session logs (`cue2.log` and `Cue2Sytem.log`). You can review the current session in-app from **View → Log**. On-disk logs live in the Cue2 user-data folder:

| Platform | Typical path |
|----------|----------------|
| **Windows** | `%APPDATA%\Techmop\Cue2\logs` — for example `C:\Users\<you>\AppData\Roaming\Techmop\Cue2\logs` |
| **macOS** | `~/Library/Application Support/Techmop/Cue2/logs` |
| **Linux** | `~/.local/share/Techmop/Cue2/logs` |

The current session is `cue2.log`. Previous sessions are kept as timestamped files (for example `cue22026-08-15T10.13.15.log`) until they are pruned. The same folder also contains the engine log (`Cue2Sytem.log`, spelled that way), which is useful if the app crashed before the session log was written.
