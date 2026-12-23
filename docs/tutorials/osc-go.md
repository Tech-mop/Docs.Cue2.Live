---
sidebar_label: Remote GO with OSC
title: Tutorial — Remote GO with OSC
cue2_version: v0.2.0:Heaviside
description: Turn on the OSC listener and fire GO from the network.
---

# Remote GO with OSC

## Steps

1. **Settings → Connections → OSC Listener**: tick **Enable OSC Listener**. Note the **UDP port** (default 8000) and **Local IPv4** address.  
2. Make sure the computer's firewall allows Cue2 to receive on that port.  
3. Select a cue in Cue2.  
4. From any OSC app on the network, send **`/Go`** to that address and port (see [OSC Input Map](../networking/osc-input-map.md)).  
5. Or send a built-in command such as **`/GoSelected`** or **`/GoNum 1`**.
6. Tick **Listen** in the **OSC Receive Monitor** to see the messages arrive.


## Tips

- Prefer **Input Map** for app-wide actions and **built-ins** for cue-addressed control.  
- Per-cue OSC triggers use exact address match on the shell.  
- With **Reply** on, send `/ping` and Cue2 answers `/pong`: a quick network check.
- Double Go Protection applies to OSC GO too.

## Learn more

- [OSC overview](../networking/osc-overview.md)  
- [OSC command reference](../networking/osc-command-reference.md)  
