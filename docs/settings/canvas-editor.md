---
sidebar_label: Canvas Editor
title: Canvas Editor
cue2_version: v0.2.0:Heaviside
description: Lay out the canvas, the screens that show it, and the target layers cues draw on.
---

# Canvas Editor

**Settings → Video/Image → Canvas Editor.** This is where you tell Cue2 which displays to use and where pictures go. It is saved with the show. For the ideas behind it, read [Canvas, screens & layers](../video/canvas-screens-layers.md) first.

<!-- IMAGE: video/canvas-editor.png
     Caption: Canvas editor stage with screens and layers.
-->
![Canvas editor](/img/docs/video/canvas-editor.png)

## The stage

The middle of the page shows the canvas with its screens and layers drawn on top.

| Action | How |
|--------|-----|
| Select | Click a screen or layer, or pick it in the tree. Click again on stacked items to cycle through them. |
| Move | Drag it. |
| Resize | Drag a handle. |
| Zoom | **−**, **+**, type a percentage, or **Ctrl+scroll**. **Fit** fits the whole canvas. |
| Pan | Middle mouse button drag. |

Each drag is one undo step.

## Canvas

Press **Canvas** to edit it.

| Property | What it does |
|----------|--------------|
| **Size** | Canvas width × height in pixels. Default 1920×1080. |
| **Test Pattern** | Draws an alignment grid across the whole canvas so you can line up projectors. |

## Screens

**+ Screen** adds a screen. **Refresh** reopens closed output windows and re-checks connected displays.

| Property | What it does |
|----------|--------------|
| **Name** | Your label. |
| **Output** | Where the screen is shown: **Virtual Output** (no window), **Window** (a normal window you can move), or a physical display by name and resolution. A display that is not connected shows as **(not found)**. |
| **Virtual Output Size** | The screen's size in pixels. **Keep Aspect** links width and height. |
| **Canvas Position** | Which part of the canvas the screen shows. |
| **Display Offset** | Moves the output window from the display's top-left corner, in pixels. |
| **Transparent** | Transparent window background. May not work when the size matches the display exactly. |
| **Test Pattern** | Test pattern on this screen only. |
| **Delete Screen** | Removes the screen. |

## Target layers

Video, image and text cues draw onto **target layers**. **+ Layer** adds one; **↑** and **↓** change which layer is drawn on top.

| Property | What it does |
|----------|--------------|
| **Name** | Shown in the inspector's target layer menu. |
| **Size**, **Keep Aspect** | Layer size in pixels. |
| **Canvas Position** | Where the layer sits on the canvas. |
| **Transparent** | See-through background so layers underneath show. |
| **Test Pattern** | Test pattern on this layer only. |
| **Lock** | Stops [Translate Layer](../control/layer-translate.md) control cues and OSC from moving or resizing the layer. |
| **Delete Layer** | Removes the layer. |

## Related

- [Canvas, screens & layers](../video/canvas-screens-layers.md)
- [Multi-screen tutorial](../tutorials/multi-screen-canvas.md)
