---
sidebar_label: Audio Input
title: Audio Input settings
cue2_version: v0.2.0:Heaviside
description: Create input patches that audio input cues use for live microphones and line inputs.
---

# Audio Input settings

**Settings → Audio → Audio Input.** An **input patch** groups one or more inputs from your recording devices. [Audio input cues](../audio/audio-input.md) play a whole patch. Patches are saved with the show.

<!-- IMAGE: settings/audio-input-patch.png
     Caption: An audio input patch with two channels, trims and meters.
     TODO: capture (see docs/meta/image-checklist.md, SET-AIN-01)
-->

## Making a patch

1. Press **New patch**.
2. Type a **Patch name**.
3. Press **Add channel** for each input (up to 64 per patch).
4. For each channel choose the recording **device** and its **channel** (numbering starts at 1).
5. Set the **Trim** for each channel and the patch **submaster trim**.

## Controls

| Control | What it does |
|---------|--------------|
| Patch name | Shown in the Audio inspector's **Audio Input** menu. |
| Submaster trim | Gain on every channel of the patch. 0 dB = unity. |
| Patch meter | Peak level after each channel trim and the submaster trim. |
| Show / Hide channels | Expands or collapses the channel list. |
| Channel device and channel | Where the sound comes from. |
| Channel trim | Gain for that input, −60 to +12 dB. 0 dB = unity. |
| Channel meter | Live level of that device channel, **before** trim. Use it to check the mic is live. |
| Remove | Removes the channel. |
| Delete | Deletes the whole patch. Check any cues that used it. |

All changes can be undone.

## Related

- [Audio input cues](../audio/audio-input.md)
- [Audio Output Patch](./audio-output-patch.md)
