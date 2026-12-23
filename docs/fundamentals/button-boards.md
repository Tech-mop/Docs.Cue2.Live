---
sidebar_label: Button boards
title: Button boards
cue2_version: v0.2.0:Heaviside
description: Lay cues out as a grid of buttons for spot effects, sound boards and non-linear shows.
---

# Button boards

A **button board** is a workspace tab that shows cues as a grid of large buttons instead of a list. It suits shows that are not run in order: spot effects, a sound board for improv, walk-in music choices, or a panel of emergency cues.

Cues on a board are normal cues. They have the same inspector, components, triggers and timing as cues in a cuelist.

<!-- IMAGE: fundamentals/button-board.png
     Caption: A button board with a few cues, one playing.
     TODO: capture (see docs/meta/image-checklist.md, FUN-BB-01)
-->

## Adding a board

Click the **+** workspace tab and choose **Button Board**. A new board is called **Button Board**; double-click the tab to rename it.

## Putting cues on the board

| Action | How |
|--------|-----|
| Create a cue in an empty cell | Click the **+** in the cell. |
| Import media | Drop files or folders onto the board. Each file becomes a cue in the next free cell. Dropping one file onto an occupied cell offers to **Replace this cue's media**. |
| Move cues from a cuelist | Drag them onto the board's tab, wait for it to open, then drop them on a cell. |
| Move a cue between cells | Drag the cell's move handle. Dropping on an empty cell moves it; dropping on another cue swaps the two. |
| Copy, cut and paste | Right-click a cell, or use the usual shortcuts. |

When you paste onto a cell that already has a cue, Cue2 asks what to do:

- **Replace this cue**
- **Shuffle row (insert and shift right)**
- **Shuffle column (insert and shift down)**
- **Place in the next available cell**

The grid grows as you fill it, adding columns until the window is full and then adding rows.

## Arranging the grid

- Drag the dividers between columns or rows to resize them. All cells in a column share a width, and all cells in a row share a height.
- Each button shows the cue's number, name and notes, with its colour along the edge.

## Selecting and editing

In Edit Mode:

- Click a cell, or drag across cells, to select cues. Shift+click and Ctrl+click (⌘+click) work as in a cuelist.
- The selected cue opens in the inspector as usual.
- Right-click a cell for **Cut**, **Copy**, **Paste**, **Delete** and **Create Cue**.

## Playing cues from a board

| Mode | To play a cue |
|------|---------------|
| Edit Mode | Click the small **play** button on the cell. |
| [Show Mode](./show-mode.md) | Click anywhere on the cell. |

A board button starts the cue the same way as GO, including its pre-wait and any continue or follow sequence. Disarmed cues do not play. The main **GO** button still starts whatever cue is selected.

You can also fire board cues from hotkeys, MIDI, OSC and timecode [triggers](./triggers.md), and from [control cues](../control/control-components.md) on any tab.

## Related

- [Cuelists](./cuelist.md)
- [Show Mode](./show-mode.md)
- [Triggers](./triggers.md)
