---
sidebar_label: Overview
title: Audio
cue2_version: v0.2.0:Heaviside
description: Audio cues, live inputs, output patches, routing, levels and the audio engine.
---

# Audio

Cue2 plays sound from files and from live inputs. Each audio cue sends its channels through a **routing matrix** to the buses of an **output patch**, and the patch sends those buses to your audio devices.

```text
File or live input ──► cue (volume · pan · rate · pitch · timeline) ──► routing matrix ──► output patch ──► device
```

## Using audio

| Page | What it covers |
|------|----------------|
| [Audio cues](./audio-components.md) | Every field in the Audio inspector |
| [Timeline, nodes & loops](./timeline.md) | Waveform, nodes, loop regions, rate and pitch changes |
| [Audio input cues](./audio-input.md) | Live microphone and line inputs |
| [Output patches](./output-patches.md) | Mapping buses to device channels |
| [Cue routing matrix](./routing-matrix.md) | Sending cue channels to patch buses |
| [Levels, pan & fades](./levels-and-fades.md) | dB ranges, pan law, fade curves, stop fade, meters |
| [Playback preferences](./playback-preferences.md) | Latency, de-click, master, output protection |
| [Formats & metadata](./formats-and-metadata.md) | Which files to use |
| [Troubleshooting](./troubleshooting.md) | Common problems |

## Under the hood

| Page | What it covers |
|------|----------------|
| [Technical: signal path](./technical-signal-path.md) | From file to device, step by step |
| [Technical: decode & buffers](./technical-decode-and-buffers.md) | Decoding, streaming, buffers and seeking |
| [Technical: mixing](./technical-mixing.md) | Gain stages and the mix maths |
