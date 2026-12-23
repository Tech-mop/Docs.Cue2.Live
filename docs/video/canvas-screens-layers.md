---
sidebar_label: Canvas, screens & layers
title: Canvas, screens, and layers
cue2_version: v0.2.0:Heaviside
description: Virtual stage, output windows, and target layers.
---

# Canvas, screens, and layers

## Hierarchy

```text
Canvas (pixel size, test pattern flag)
├── Screen / VideoOutputDevice (window on a monitor, region on canvas)
└── Target layers (rect, name, lock) — draw targets for video/text
```

<!-- IMAGE: video/canvas-editor.png
     Caption: Canvas editor stage with screens and layers.
-->
![Canvas editor](/img/docs/video/canvas-editor.png)

## Canvas

- Default size **1920×1080**.  
- **Test pattern** draws a full-canvas alignment grid; each screen shows its intersection so multi-projector edges can be aligned.  

## Screens

Each screen is an **output window**. Its **Output** is a physical display, a movable **Window**, or a **Virtual Output** (no window). Position the screen's rectangle on the canvas to choose which part of the picture that window shows. Screens side by side make one wide picture.

If a display is unplugged, its output window closes; when the display comes back, the window reopens on it rather than jumping to another screen.

## Layers

| Property | Role |
|----------|------|
| Id | Target for components and OSC `/Layer/{id}/…` |
| Name | Operator label |
| Position / size | Geometry on the canvas |
| Locked | Blocks Translate Layer cues and OSC moves |
| Transparent | See-through background so lower layers show |

Layers are drawn in the order of the list: use **↑** / **↓** in the Canvas Editor to bring one to the front. [Translate Layer](../control/layer-translate.md) cues can move or resize a layer during the show, and OSC can set its position and size when it is unlocked.

In the Canvas Editor, clicking again on a spot where screens or layers overlap cycles through them. See [Canvas Editor](../settings/canvas-editor.md).

## Related

- [Display graph (technical)](./technical-display-graph.md)  
- [Canvas editor settings](../settings/canvas-editor.md)  
