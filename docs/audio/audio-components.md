---
sidebar_label: Audio cues
title: Audio cues
cue2_version: v0.2.0:Heaviside
description: Everything in the Audio inspector, from choosing a file to rate, pitch, fades, outputs and routing.
---

# Audio cues

An **audio cue** is any cue with an **audio component** on it. The component plays the sound from a media file, or from a live input (see [Audio input cues](./audio-input.md)), for the length of the cue's content phase.

A cue holds **one** audio component. Its source is either an **audio file** or an **audio input**, never both. If you need two files at once, use two cues, usually grouped together.

## Making an audio cue

- Drag one or more audio files (or a folder) from your file browser onto the cuelist. Cue2 makes one cue per file. See [Importing media](../fundamentals/importing-media.md).
- Or select a cue, open the **Audio** inspector tab and press **Select File**. You can also drag a file onto the **URL** field.

Any audio file that FFmpeg can decode will work. Video files work too; only their sound is used. See [Formats & metadata](./formats-and-metadata.md) for recommendations.

<!-- IMAGE: audio/waveform-inspector.png
     Caption: Audio inspector with the timeline open.
-->
![Audio inspector](/img/docs/audio/waveform-inspector.png)

## The Audio inspector

The Audio tab is split into a file row, a set of fields, an **Output** row, the **Routing Matrix** and the **Timeline**. A small dot on the tab label shows when the cue has audio.

### File

| Control | What it does |
|---------|--------------|
| **Select File** | Opens a file browser to choose the audio file. It opens in the folder of the cue's current file, or else the last folder you picked a media file from. If Cue2 can't read the file you choose or type, it logs the reason, does not add it, and puts the previous path back. |
| **URL** | The path of the file. Paste or drag a file here to replace it. When [media backup](../tutorials/media-backup.md) is on, this points into the show folder once the copy has finished. |
| **Delete** | Removes the audio component from the cue. The file on disk is not touched. |
| **Audio Input / Setup Audio Inputs** | Shown only while the cue has no audio file. Picks a live input patch instead of a file. |

### Times

All times are typed as minutes, seconds and milliseconds (`m:s.ms`, for example `1:02.500`).

| Field | Meaning |
|-------|---------|
| **Start Time** | Where in the file playback begins. Default is the start of the file. |
| **End Time** | Where playback ends. Blank means the end of the file. |
| **Duration** | How long one pass takes, from Start to End, at the current play rate. |
| **File Duration** | Length of the whole file. Read only. |

You can also drag the start and end flags in the timeline's time bar.

### Level, pan and looping

| Field | Default | Meaning |
|-------|---------|---------|
| **Volume** | 0 dB | Overall level of the cue, from silence up to +12 dB. Type a value or drag up and down on the field. |
| **Pan** | C | Left/right balance before the routing matrix. Stereo files only. Type `C`, `L`, `R`, `L50`, `R25`, or a number from −100 to 100. |
| **Loop** | Off | Repeats the whole Start-to-End region until the cue is stopped. Overrides Playcount. |
| **Playcount** | 1 | How many times the Start-to-End region plays before the cue ends. |

For looping only part of a file, use [timeline nodes](./timeline.md).

### Rate and pitch

| Field | Default | Meaning |
|-------|---------|---------|
| **Rate** | 1 | Playback speed, from 0.1 to 8. `0.5` is half speed, `2` is double speed. Rate changes the cue's length. |
| **Keep Pitch** | Off | When on, musical pitch is held while the rate changes (like time-stretching). When off, faster playback also sounds higher, like tape. |
| **Pitch** | 0 ¢ | Pitch shift in cents, from −2400 to +2400. 100 cents is one semitone. Works on its own, without changing the rate. |

Rate and pitch can also change across a file with [timeline nodes](./timeline.md), and can be faded live with a [Fade control](../control/fades.md).

### Fades

| Field | Meaning |
|-------|---------|
| **Fade in** | Time to rise from silence when the cue starts. `0` starts at full level. |
| **Fade out** | Time to fall to silence at the end of the cue and when the cue is stopped. `0` uses the session **Stop Fade Out** on stop. |
| **Curve menus** | Beside each fade time. Choose **Linear**, **S-Curve**, **Exponential** or **Logarithmic**. The waveform draws the chosen shape. |

See [Levels, pan & fades](./levels-and-fades.md) for how the curves sound.

### Output

The **Output** menu chooses where the cue's sound goes:

- an **audio output patch** by name (the usual choice), or
- **Direct Output: device name**, straight to a playback device without a patch.

**Setup Audio Patches** opens **Settings → Audio → Audio Output Patch**. A cue with no output does not make sound. If the patch it used has been deleted, the menu shows **Missing patch: name**.

New cues get their output from [Audio Defaults](../settings/component-defaults.md).

### Routing Matrix

The matrix sends each channel of the file to the buses of the chosen patch. Rows are file channels; columns are patch buses. See [Cue routing matrix](./routing-matrix.md).

### Timeline

The **Timeline** section shows the waveform. You can zoom, set start and end, place numbered nodes, loop regions, draw volume changes and preview from any point. It has its own page: [Timeline, nodes & loops](./timeline.md).

## While the cue plays

- The cue appears in the active cues area with a progress bar. With **Settings → Audio → Level meters** on, a thin level meter is drawn in that progress row.
- Changes to volume, pan, rate, pitch and the routing matrix are heard straight away.
- Click or drag the timeline ruler to move the playing cue to another point.

## Editing several cues at once

With **Multi-edit cues** on (Settings → General), changing a field while several cues are selected changes it on every selected cue that has an audio component. If none of them have audio yet, choosing a file adds audio to all of them.

## Warnings

| You see | Meaning | Fix |
|---------|---------|-----|
| **No Audio File** | No file chosen yet. | Choose a file, or pick an audio input. |
| **No Output** in the Output menu | No patch or device assigned. | Choose a patch or device. |
| **Missing patch** | The patch was deleted or not loaded. | Choose another patch. |
| Red border around the URL field | The file is missing: it has moved, or the drive is not connected. | Use **File → Show Files → Check File Presence**, then relink. |

## Related

- [Timeline, nodes & loops](./timeline.md)
- [Audio input cues](./audio-input.md)
- [Output patches](./output-patches.md)
- [Cue routing matrix](./routing-matrix.md)
- [Levels, pan & fades](./levels-and-fades.md)
