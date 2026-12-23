---
sidebar_label: MIDI trigger a cue
title: Tutorial — MIDI trigger a cue
cue2_version: v0.2.0:Heaviside
description: Start a cue from a MIDI note or CC.
---

# MIDI trigger a cue

## Steps

1. **Settings → Connections → MIDI**: add your controller under **Add input:** and switch on **Enable MIDI**.  
2. Select a cue. In the Shell inspector, find **Triggers → MIDI**.  
3. Tick **MIDI**.  
4. Press **Capture** and hit the key or pad on your controller. Or set the type (e.g. Note On), channel (0 = any) and note number by hand.  
5. Leave **Val** off unless you need an exact velocity or CC value.  
6. Make sure the cue is armed, then press the key on your controller.

To make a controller run the main GO instead of one cue, use the [MIDI Input Map](../networking/midi-input-map.md).


## Learn more

- [Triggers](../fundamentals/triggers.md)  
- [MIDI overview](../networking/midi-overview.md)  
