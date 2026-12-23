---
sidebar_label: Button board for sound effects
title: Tutorial — Button board for sound effects
cue2_version: v0.2.0:Heaviside
description: Build a grid of spot sound effects you can fire in any order.
---

# Button board for sound effects

Make a board of spot effects (doorbell, phone, thunder) that can be fired in any order, alongside the main cuelist.

## Steps

1. Click the **+** workspace tab and choose **Button Board**. Double-click the tab and name it "Spot FX".
2. Select all the effect files in your file browser and drop them onto the board. Each becomes a cue in its own cell.
3. Click each cell and set the output patch and level in the **Audio** tab, as for any cue.
4. Give each cue a colour so it stands out. Resize rows and columns by dragging the dividers.
5. Optional: give the important ones a **Hotkey** trigger in the Shell inspector.
6. Switch to **Show Mode** (Ctrl+Shift+E, or ⌘+Shift+E on macOS). Click anywhere on a cell to fire it.

## Tips

- The main **GO** still runs the selected cue in the cuelist tab you are on, so a board doesn't get in the way of the running show.
- To stop an effect early, use the active cues area or **Stop all**.

## Learn more

- [Button boards](../fundamentals/button-boards.md)
- [Show Mode](../fundamentals/show-mode.md)
