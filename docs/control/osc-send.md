---
sidebar_label: OSC send
title: OSC send
cue2_version: v0.2.0:Heaviside
description: Send an OSC message to a lighting desk, media server or other device when a cue runs.
---

# OSC send

An **OSC send** component sends one OSC message when its cue runs. Use it to fire lighting cues, trigger a media server, or GO another Cue2 machine.

## Adding one

1. Set up the destination first in [OSC connections](../networking/osc-connections.md).
2. Select the cue and open the **Connection** tab.
3. Choose the connection from **Select Connection**, e.g. `OSC - Lighting desk`.
4. Fill in the card.

| Field | What to type |
|-------|--------------|
| Address | The OSC path, starting with `/`, e.g. `/eos/cue/1/12/fire`. You can type arguments after a space (`/jump 2`) and they move into the arguments field. |
| Arguments | Optional. Numbers, `"quoted strings"` and `true`/`false`, separated by spaces or commas, e.g. `1 0.5 "hello" true`. |
| **Test** | Sends the message now without running the cue. |

A cue can hold several OSC send components, to the same or different connections.

## Related

- [OSC connections](../networking/osc-connections.md)
- [OSC overview](../networking/osc-overview.md)
