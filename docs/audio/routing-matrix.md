---
sidebar_label: Cue routing matrix
title: Cue routing matrix
cue2_version: v0.2.0:Heaviside
description: The per-cue matrix that sends each channel of a cue to the buses of its output patch.
---

# Cue routing matrix

Each audio cue, and each video cue that uses its embedded audio, has a **routing matrix**. It sets how much of each channel of the cue goes to each bus of the cue's [output patch](./output-patches.md).

<!-- IMAGE: audio/cue-routing-matrix.png
     Caption: Routing matrix in the Audio inspector.
-->
![Cue routing matrix](/img/docs/audio/cue-routing-matrix.png)

## Reading the matrix

- **Rows** are the cue's source channels (for a stereo file: channel 1 and channel 2). For an [audio input cue](./audio-input.md) there is a single **Submaster** row.
- **Columns** are the buses of the chosen output patch, using the patch's bus names.
- Each **cell** is a level from −60 dB (off) to 0 dB. Leave a cell blank to turn it off.

A new cue starts with a one-to-one map: channel 1 to the first bus, channel 2 to the second, and so on, and an audio input's Submaster goes to every bus at 0 dB.

## Order of processing

```text
decoded sound
  → timeline volume, rate and pitch
  → cue volume × master volume
  → pan (stereo sources only)
  → routing matrix            ← this page
  → patch submaster and patch grid (or direct device)
  → output protection (max / min level)
  → audio device
```

## Changing levels live

- Edits to the matrix are heard straight away on a playing cue.
- A [Fade control](../control/fades.md) can fade one or more matrix cells on a playing cue. Choose **Routing Matrix** as the fade property, then select the cells and set their target levels.
- The matrix is saved with the cue.

When you change the patch (add or remove buses), the matrix in an open inspector updates without reselecting the cue.

## Related

- [Output patches](./output-patches.md)
- [Levels, pan & fades](./levels-and-fades.md)
- [Technical: mixing](./technical-mixing.md)
