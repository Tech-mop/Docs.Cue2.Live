---
sidebar_label: Zero to text
title: Tutorial — Zero to text
cue2_version: v0.2.0:Heaviside
description: Display a text overlay on a video layer.
---

# Zero to text

Put readable text on a target layer.

## Steps

1. Ensure a **target layer** exists ([canvas editor](../settings/canvas-editor.md)).  
2. Create a cue (Ctrl+N).  
3. In the **Text** tab press **Add Text Component**.  
4. Enter content. Optionally enable **BBCode** for rich markup.  
5. Assign the **target layer**.  
6. Set **duration** (seconds), or `0` to hold until stop.  
7. Adjust font size, colour, outline, margins, and alignment for readability.  
8. GO.

<!-- IMAGE: tutorials/zero-to-text-01.png
     Caption: Text component fields and output preview.
-->
![Text overlay setup](/img/docs/tutorials/zero-to-text-01.png)

## Tips

- Use outline and contrast colours over bright video.  
- Use a font that is installed on the playback computer too, or stay with the default font.  
- Put text on a layer above the video layer so it is drawn on top.
- Use **Fade in** / **Fade out** with an S-Curve for gentle caption changes.

## Learn more

- [Text cues](../video/text-overlays.md)  
- [Canvas, screens & layers](../video/canvas-screens-layers.md)  
