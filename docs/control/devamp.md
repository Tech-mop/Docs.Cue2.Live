---
sidebar_label: Devamp
title: Devamp
cue2_version: v0.2.0:Heaviside
description: Let a looping cue finish its current pass and move on.
---

# Devamp

**Vamping** is holding on a loop until the action on stage catches up: underscore under a scene that runs a different length every night, a door-knock loop until the actor answers. **Devamp** is the release: the loop finishes the pass it is on, and the cue carries on to whatever comes next.

## What Devamp does

On every playing copy of the target cue, Devamp works on the **innermost** loop that is currently repeating:

1. If a [timeline loop region](../audio/timeline.md#loop-regions) is repeating, it plays to the end of this pass and then continues past the node.
2. Otherwise, the cue's remaining **Playcount** or **Loop** is dropped, so the file plays to the end of this pass and stops.

Child cues of a group are included. Devamping again releases the next loop out.

## Adding a Devamp

In the **Control** tab of the releasing cue, press **Add control: Devamp** and pick the target. A Devamp can't target its own cue; put it in a separate cue.

There is no keyboard shortcut or OSC command for Devamp; put it in a cue and GO that cue (from the list, a hotkey, a trigger or a button board).

If the target isn't playing, nothing happens and a warning is written to the log.

<!-- IMAGE: control/devamp.gif
     Caption: A looping region on the timeline, then a Devamp cue releasing it at the end of the pass.
     TODO: capture (see docs/meta/image-checklist.md, CTL-DVMP-01)
-->

## Example: underscore that ends on cue

1. Audio cue **10** "Underscore": on its [timeline](../audio/timeline.md), set a node at the end of the looping section with **Continue** off and **Loop** ticked. The tail after it is the ending.
2. Cue **11** "Underscore out": add a **Devamp** control targeting cue 10.
3. GO 10 at the top of the scene. It loops until you GO 11, then finishes the current pass and plays the ending.

## Related

- [Audio timeline](../audio/timeline.md)
- [Control components](./control-components.md)
