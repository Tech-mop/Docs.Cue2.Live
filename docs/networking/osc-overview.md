---
sidebar_label: OSC overview
title: OSC overview
cue2_version: v0.2.0:Heaviside
description: The four ways Cue2 uses OSC.
---

# OSC overview

OSC (Open Sound Control) is a simple network message: an address like `/Go`, optionally with values. Cue2 uses it in four ways:

| | Direction | Where you set it up |
|--|-----------|---------------------|
| **Built-in commands** – `/GoNum 12`, `/StopSelected`, `/Layer/1/pos`, queries… | In | Always available when the listener is on. [Reference](./osc-command-reference.md) |
| **Cue OSC triggers** – an exact address GOs one cue | In | Shell inspector → Triggers. [Triggers](../fundamentals/triggers.md#osc) |
| **OSC Input Map** – an address triggers an app action (GO, Stop All, Save…) | In | Settings → Connections → OSC Listener → OSC Input Map. [Input Map](./osc-input-map.md) |
| **OSC send** – a cue sends a message | Out | Settings → Connections → OSC Connections, then the Connection tab. [OSC send](../control/osc-send.md) |

Incoming messages are tried in that order, and the first match wins. See [OSC listener](./osc-listen.md#what-happens-to-a-message).

Cue2 can also receive and send timecode over OSC. See [Timecode](../settings/timecode.md).

## Quick start

1. **Settings → Connections → OSC Listener**: tick **Enable OSC Listener** and note the **UDP port** (8000) and **Local IPv4**.
2. On the remote device, send `/Go` to that address and port.
3. Watch the **OSC Receive Monitor** to see it arrive.

## Related

- [OSC to GO tutorial](../tutorials/osc-go.md)
- [OSC command reference](./osc-command-reference.md)
