---
sidebar_label: Layout
title: Video layout (Expand and Stretch)
cue2_version: v0.2.0:Heaviside
description: How Expand and Stretch size and fit a picture in its target layer.
---

# Video layout (Expand and Stretch)

A video or image is drawn inside its **target layer**. Two settings decide how it fits. Anything outside the layer is cropped.

## Expand – how big the picture's area is

| Option | Result |
|--------|--------|
| **Keep Size** | The file's own pixel size. It won't grow to fill the layer. |
| **Ignore Size** (default) | Fills the whole layer. Use Stretch to control the fit. Recommended. |
| **Fit Width Proportional** | Matches the layer width; height follows the picture's shape. |
| **Fit Height Proportional** | Matches the layer height; width follows the picture's shape. |

## Stretch – how the picture fills that area

| Option | Result |
|--------|--------|
| **Scale** | Stretches to fill. May distort. |
| **Tile** | Repeats the picture to fill. |
| **Keep** | Original size, top-left. May crop or leave gaps. |
| **Keep Centered** | Original size, centred. |
| **Keep Aspect** | Fits inside without cropping, top-left. |
| **Keep Aspect Centered** (default) | Fits inside without cropping, centred: letterbox or pillarbox. |
| **Keep Aspect Covered** | Fills the area without distorting; edges are cropped. |

## Common looks

| Look | Expand | Stretch |
|------|--------|---------|
| Whole picture, black bars if needed | Ignore Size | Keep Aspect Centered |
| Fill the screen, crop the edges | Ignore Size | Keep Aspect Covered |
| Stretch to fit exactly | Ignore Size | Scale |
| Pixel-for-pixel | Keep Size | Keep Centered |

Changes apply straight away, even to playing cues. Moving or resizing the layer keeps these settings.

## Related

- [Video cues](./video-components.md)
- [Canvas, screens & layers](./canvas-screens-layers.md)
