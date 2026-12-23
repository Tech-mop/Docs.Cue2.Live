---
sidebar_label: OSC listener
title: OSC listener
cue2_version: v0.2.0:Heaviside
description: Receive OSC so other devices can control Cue2.
---

# OSC listener

The OSC listener lets other devices (a lighting desk, a tablet app, another computer) control Cue2. Set it up in **Settings → Connections → OSC Listener**. Settings are saved with the show.

<!-- IMAGE: networking/osc-listen.png
     Caption: OSC Listener settings and receive monitor.
-->
![OSC Listener](/img/docs/networking/osc-listen.png)

## Settings

| Setting | Default | What it does |
|---------|---------|--------------|
| **Enable OSC Listener** | Off | Opens the receive port. The status beside it shows whether it is listening. |
| **UDP port** | 8000 | Port to receive OSC on (1–65535). |
| **TCP** | Off | Also accept OSC over TCP (length-prefixed packets), on the TCP port beside it. It can be the same number as the UDP port. |
| **Session name** | empty | If set, every message must start with `/{Session name}/`, for example `/MyShow/Go`. Messages without it are rejected. Useful when several shows share a network. |
| **Local IPv4** | | This computer's addresses, to type into the sending device. |
| **Reply** | | Answers `/ping`, `/playhead`, `/active` and `/cue/status` back to the sender. |
| **Push playhead** | | Sends `/reply/playhead` to the last device that sent OSC whenever the playhead moves. |
| **Allowlist** | empty | Comma-separated IP addresses allowed to send. Empty lets everyone in. When set, this computer (loopback) is always allowed. Press **Apply**. |
| **Built-in commands** | | Opens the list of commands Cue2 understands. See the [command reference](./osc-command-reference.md). |

## What happens to a message

Each incoming message is checked in this order. The first match wins and the rest are skipped:

1. **[Built-in commands](./osc-command-reference.md)** such as `/Go` or `/GoNum 12`.
2. **[Cue OSC triggers](../fundamentals/triggers.md#osc)** on armed cues.
3. **[OSC Input Map](./osc-input-map.md)** bindings.

So don't give a cue trigger the same address as a built-in command; the cue will never fire.

[OSC timecode inputs](../settings/timecode.md) also see every message, whatever else it matches.

## OSC Receive Monitor

Tick **Listen** to print incoming messages in the monitor at the bottom of the page. **Clear** empties it. Use it to check the address and arguments a device is really sending.

## Related

- [OSC Input Map](./osc-input-map.md)
- [OSC command reference](./osc-command-reference.md)
- [OSC to GO tutorial](../tutorials/osc-go.md)
