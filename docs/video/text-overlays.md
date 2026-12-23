---
sidebar_label: Text cues
title: Text cues
cue2_version: v0.2.0:Heaviside
description: Put titles, captions and surtitles on a target layer, and every field of the Text inspector.
---

# Text cues

A **text component** draws text on a [target layer](./canvas-screens-layers.md): titles, scene captions, surtitles, a "please silence your phones" slide. It is edited in the **Text** inspector tab.

## Making a text cue

1. Create a cue (Ctrl+N / ⌘N) and open the **Text** tab.
2. Press **Add Text Component**.
3. Choose a **Layer**, type the **Content**, and GO.

See [Zero to text](../tutorials/zero-to-text.md) for a step-by-step version.

<!-- IMAGE: video/text-inspector.png
     Caption: Text inspector with content, typography row and preview.
     TODO: capture (see docs/meta/image-checklist.md, VID-TXT-01)
-->

## Fields

| Field | What it does |
|-------|--------------|
| **Layer** | Target layer to draw on. |
| **Dur** | How long the text stays up, in seconds. `0` = until the cue is stopped. |
| **Op%** | Opacity, 0–100 %. |
| **Fade in** / **Fade out** | Fade times, each with a curve menu (Linear, S-Curve, Exponential, Logarithmic). Fade out `0` uses the session Stop fade when stopped. |
| **Content** | The text. |
| **BBCode** | Treat the content as BBCode, e.g. `[b]bold[/b]`, `[color=yellow]…[/color]`. |
| **Font** | A font installed on this computer. **Default** uses Cue2's font. If the show moves to a computer without that font, the default is used. |
| **H** / **V** | Horizontal and vertical alignment in the layer. |
| **Size** | Font size in pixels. |
| **Col** | Text colour. |
| **Pad** | Margin inside the layer, in pixels. |
| **Out** | Outline thickness, with its colour. Helps text read over video. |
| **Wrap** | Wrap long lines to the layer width. |
| **BG** | A background box behind the text, with its colour (default black at 55 %). |
| **Preview** | Shows how it will look. Never affects the outputs. |

Starting values come from [Text Defaults](../settings/component-defaults.md#text-defaults).

If the display time ends while the text is still fading in, it fades out smoothly from wherever it got to.

## Captions from a video

A text component on the same cue as a video can show that video's captions instead of fixed text. See [Subtitles](./subtitles.md).

## Related

- [Zero to text](../tutorials/zero-to-text.md)
- [Text Defaults](../settings/component-defaults.md#text-defaults)
