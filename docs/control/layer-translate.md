---
sidebar_label: Translate Layer
title: Translate Layer
cue2_version: v0.2.0:Heaviside
description: Move or resize a canvas target layer from a cue.
---

# Translate Layer

A **Translate Layer** control moves and/or resizes a [target layer](../video/canvas-screens-layers.md) on the canvas, either instantly or over a time. Everything on that layer moves with it. Use it for simple picture-in-picture moves, sliding a caption off screen, or resetting a layer between scenes.

| Setting | What it does |
|---------|--------------|
| **Layer** | The target layer. |
| **Mode** | **Absolute**: go to these values. **Relative**: change by these amounts. |
| **Size** (tick to use) | New width × height in pixels. |
| **Position** (tick to use) | New canvas position X, Y. |
| **Fade** | How long the move takes. `0` = instant. |

A **locked** layer can't be moved; the control logs a warning instead. Unlock it in the [Canvas Editor](../settings/canvas-editor.md#target-layers).

The move changes the layer for the rest of the session, like dragging it in the Canvas Editor. Add another Translate Layer cue to put it back.

OSC can also set a layer instantly: `/Layer/{id}/pos {x} {y}` and `/Layer/{id}/size {w} {h}`.

## Related

- [Canvas, screens & layers](../video/canvas-screens-layers.md)
- [Control components](./control-components.md)
