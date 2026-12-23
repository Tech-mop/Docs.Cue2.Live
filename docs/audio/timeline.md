---
sidebar_label: Timeline, nodes & loops
title: Timeline, nodes & loops
cue2_version: v0.2.0:Heaviside
description: The waveform timeline in the Audio and Visual inspectors - zoom, start and end, numbered nodes, loop regions, volume, rate, pitch and opacity changes.
---

# Timeline, nodes & loops

The **Timeline** section of the Audio and Visual inspectors shows the file as a waveform with a time ruler. Use it to:

- set the start and end of the cue,
- see and shape the fades,
- add **numbered nodes** that split the file into regions,
- loop a region a set number of times, or until a [Devamp](../control/devamp.md),
- change volume, play rate, pitch and (for video) opacity across the file,
- preview from any point, and seek a playing cue.

The audio and video timelines work the same way. Differences for video are listed [at the end](#video-timeline).

<!-- IMAGE: audio/timeline-nodes.gif
     Caption: Adding a node, dragging it, and setting a loop region.
     TODO: capture (see docs/meta/image-checklist.md, AUD-TL-01)
-->

## Moving around

| Action | How |
|--------|-----|
| Fit the whole file | **Fit** |
| Zoom in or out | **+** and **−**, or **Ctrl+scroll** (**⌘+scroll** on macOS) over the waveform. Zoom centres on the pointer. |
| Pan | Drag the waveform, or use the scrollbar under it |
| Fit the cue's start-to-end region | Double-click the waveform |

You can zoom from the whole file down to a 50 ms window. A readout shows how much time is visible. Hover over the waveform to see the time under the pointer on the ruler.

## Start, end and fades

- The **start** and **end flags** in the time bar can be dragged. They set the same values as **Start Time** and **End Time**.
- **Fade in** and **fade out** show as wedges at the start and end of the region, with a thin bar and a flag at the bottom of the waveform. The wedge follows the chosen fade curve.

## Playhead and preview

| Action | How |
|--------|-----|
| Park the playhead | Click the top ruler |
| Play the cue from the playhead | **Play** (it becomes **Pause** while the cue is playing) |
| Seek a playing cue | Drag along the ruler while the cue plays |

Preview playback uses the cue's real output, routing and levels.

## Nodes

A **node** is a numbered marker on the file. Nodes split the file into **regions**. A region is the stretch of file *before* a node, back to the previous node (or to the start time).

**To add a node**, click the waveform, or press **Add node** to place one in the middle of the longest gap. You can have up to 32 nodes. There is always a fixed last node at the end of the file, shown as **EOF**. It cannot be moved or deleted.

Each node appears twice on the waveform:

- a **square handle** with a slice line: drag it to move the node in time,
- a **filled circle** on the volume line: drag it to change both time and level.

All nodes are also listed under the waveform, where you can type exact values.

### The node list

| Column | Meaning |
|--------|---------|
| **#** | Node number, in time order. **EOF** is the end of the file. |
| **×** (no heading) | Delete the node. |
| **Time** | Position in the file. |
| **Vol** | Volume at this node, relative to the cue's volume (0 dB means no change, up to +12 dB). |
| **Op** | Opacity at this node, 0–100 % of the cue's opacity. Video only. |
| **Rate** | Play rate at this node, relative to the cue's rate (1 means no change). |
| **Pitch** | Pitch at this node in cents, added to the cue's pitch. |
| **Interp** | How values travel from the previous node to this one: **Linear** (a straight ramp), **Snap** (jump at the node) or **Bezier** (a smooth curve). |
| **Continue** | On (default): play straight through this node. The node only changes level, rate, pitch or opacity. Off: the node ends a region that can repeat. |
| **Loop** | Repeat the region before this node until the cue is stopped or devamped. Only shown when Continue is off. |
| **n** | How many times the region before this node plays. Only shown when Continue is off. Ignored while Loop is ticked. |

Volume is drawn on the waveform as a line. Rate is drawn in cyan and pitch in violet; edit those two in the list.

Before the first node, values stay at that first node's values.

### Loop regions

When a node has **Continue** off, the region before it can play more than once:

- set **n** to play it a fixed number of times, or
- tick **Loop** to repeat it until the cue is stopped or a [Devamp](../control/devamp.md) control releases it.

Loop regions are drawn as a bracket along the bottom of the waveform with their count (`×3`) or `∞`.

The cue's own **Playcount** and **Loop** then repeat the whole sequence of regions.

### How the timeline affects cue length

The cuelist and the [Timeline inspector](../fundamentals/inspector.md#timeline-tab) show each region at its real playing length, including repeats and rate changes. A cue with an infinite loop region has an open-ended duration.

## Vamp and devamp

A common pattern for underscore:

1. Put a node at the end of the bar you want to vamp on. Turn **Continue** off and tick **Loop**.
2. Make a separate cue with a **Devamp** control that targets the music cue.
3. GO the music. It loops the vamp region.
4. GO the devamp cue. The music finishes the current pass and then plays on to the end.

See [Devamp](../control/devamp.md) for the full rules.

## Video timeline

The Visual inspector has the same timeline, with these differences:

- The **Op** (opacity) column is added.
- Volume, pitch and the waveform only show when the file has audio and **Use Embedded Audio** is on.
- Still images have no timeline.
- House outputs follow the regions and rate changes. The small inspector preview plays at a constant rate.

## Related

- [Audio cues](./audio-components.md)
- [Video cues](../video/video-components.md)
- [Devamp](../control/devamp.md)
- [Fades (control)](../control/fades.md)
