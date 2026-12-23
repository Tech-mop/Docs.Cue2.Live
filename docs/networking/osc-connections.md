---
sidebar_label: OSC connections
title: OSC connections
cue2_version: v0.2.0:Heaviside
description: Named OSC destinations that OSC send cues and OSC timecode outputs use.
---

# OSC connections

An **OSC connection** is a named destination (for example `Lighting desk`) that cues send OSC to. Set them up in **Settings → Connections → OSC Connections**. They are saved with the show.

<!-- IMAGE: networking/osc-connections.png
     Caption: OSC Connections page with one UDP and one TCP connection.
     TODO: capture (see docs/meta/image-checklist.md, NET-OSC-01)
-->

## Making a connection

Press **New OSC Connection**, then fill in:

| Field | What it is |
|-------|-----------|
| **Name** | Shown in the Connection inspector's menu. |
| **Xport** | **UDP** or **TCP**. Use what the receiving device expects; UDP is most common. |
| **Interface** | Which network adapter to send from, when the computer has more than one. |
| **Destination** | IP address or host name of the receiving device. |
| **Port** | The port it listens on. |

TCP connections show a status light and a **Retry** button.

## Testing

At the bottom of the page, type a path (and optional arguments, e.g. `/lx/go 12`) and press **Test send**. Choose one connection or all of them.

Tick **Listen** in **OSC Send Monitor** to see every message Cue2 sends.

## Moving to another venue

Connections are stored in the show. When the network changes, update the **Destination** and **Interface** here; cues that use the connection follow it.

## Related

- [OSC send cues](../control/osc-send.md)
- [OSC listener](./osc-listen.md)
- [Timecode settings](../settings/timecode.md)
