---
sidebar_label: Vamp and devamp
title: Tutorial — Vamp and devamp
cue2_version: v0.2.0:Heaviside
description: Loop a section of music until the stage is ready, then release it into the ending.
---

# Vamp and devamp

Loop the middle of a music cue for as long as the scene needs, then let it play out to its ending on a second GO.

## What you need

- A music file with an intro, a section that can loop cleanly, and an ending.
- An output patch ([Zero to audio](./zero-to-audio.md)).

## Steps

### 1. Make the music cue

Drop the file on the cuelist. Number it **10** and name it "Underscore".

### 2. Mark the loop

In the **Audio** tab, go to the **Timeline**:

1. Click the waveform where the loop section **starts** to add a node. Leave its **Continue** on.
2. Click where the loop section **ends** to add a second node.
3. In the node list, turn **Continue** off for the second node and tick **Loop**.
4. Play from just before the second node with the timeline **Play** button and nudge the node until the loop is seamless. Zoom in with Ctrl+scroll for accuracy.

The waveform now shows a loop bracket with `∞` over the section.

### 3. Make the release cue

1. Create cue **11** "Underscore out".
2. In the **Control** tab press **Add control: Devamp** and target cue **10**.

### 4. Run it

1. GO cue 10. It plays the intro and then repeats the loop section.
2. When the stage is ready, GO cue 11. Cue 10 finishes the pass it is on and plays the ending.

## Variations

- Set **n** on the node instead of **Loop** to repeat a fixed number of times with no release cue.
- Put the music in a group with other cues: a Devamp aimed at the group releases loops in its children too.
- Fire cue 11 from a [MIDI trigger](./midi-trigger.md) or a [button board](./button-board.md) so the MD or stage manager can release it.

## Learn more

- [Devamp](../control/devamp.md)
- [Timeline, nodes & loops](../audio/timeline.md)
