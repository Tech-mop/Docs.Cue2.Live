---
sidebar_label: Subtitles & captions
title: Subtitles and captions
cue2_version: v0.2.0:Heaviside
description: Show a video's text subtitles, or a subtitle file beside it, through a text component.
---

# Subtitles and captions

Cue2 can show **text** subtitles that belong to a video, in time with the picture, using a [text component](./text-overlays.md) on the same cue for the look.

## Where subtitles come from

- **Inside the video file**: text subtitle tracks in the container (e.g. MKV or MP4 with SRT/ASS/mov_text tracks).
- **A file next to the video** with the same base name: `.srt`, `.vtt`, `.webvtt`, `.ass`, `.ssa`, `.sub`, `.sbv`, `.lrc`, `.ttml` or `.dfxp`. A language part in the name is recognised, e.g. `show.en.srt` next to `show.mp4`.

Picture-based subtitles (DVD/Blu-ray bitmap tracks) are not supported.

## Showing them

When a video has text subtitles, the Visual inspector shows a **Captions:** row.

1. If the cue has no text component yet, press **+ Text**.
2. Tick **Link to Text**.
3. Choose the track from the menu.
4. Style the captions in the **Text** tab: layer, font, size, outline, background.

While the video plays, the text shows the caption for the current moment of the video. Captions follow the video's own time, so they stay in sync through rate changes, seeks and loops. The text's duration follows the video.

## Moving the show

Media backup copies the video but not a subtitle file next to it. Copy subtitle files into the show's `Video` folder yourself, next to the copied video, with the same base name.

## Related

- [Text cues](./text-overlays.md)
- [Video cues](./video-components.md)
- [Technical: decode & present](./technical-decode-and-present.md)
