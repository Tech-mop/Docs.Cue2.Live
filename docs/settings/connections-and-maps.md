---
sidebar_label: Connections
title: Connections settings
cue2_version: v0.2.0:Heaviside
description: OSC connections, the OSC listener and input map, MIDI devices and input map, and timecode.
---

# Connections settings

The **Connections** branch of the Settings tree holds everything that talks to other equipment. All of it is saved with the show.

| Page | What it's for | Manual |
|------|---------------|--------|
| **OSC Connections** | Named places to send OSC to (desks, media servers, other Cue2 machines). | [OSC connections](../networking/osc-connections.md) |
| **OSC Listener** | Receive OSC so other devices can control Cue2. | [OSC listener](../networking/osc-listen.md) |
| ↳ **OSC Input Map** | Which OSC address triggers GO, Stop All, Save and the other app actions. | [OSC Input Map](../networking/osc-input-map.md) |
| **MIDI** | Which MIDI inputs and outputs this show uses, and **Panic**. | [MIDI overview](../networking/midi-overview.md) |
| ↳ **MIDI Input Map** | Which MIDI message triggers each app action. | [MIDI Input Map](../networking/midi-input-map.md) |
| **Timecode** | Timecode inputs, outputs and clocks. | [Timecode](./timecode.md) |

Each page that sends or receives has a **monitor** at the bottom. Tick **Listen** to log the traffic and **Clear** to empty it.

## Related

- [Networking overview](../networking/index.md)
