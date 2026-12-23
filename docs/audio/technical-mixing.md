---
sidebar_label: Technical — Mixing
title: Technical — Mixing engine
cue2_version: v0.2.0:Heaviside
description: AudioMixMatrix rules for volume, pan, routing, and patches.
---

# Technical — Mixing engine

`AudioMixMatrix` is a pure float PCM utility (no Godot/SDL dependency) used by live playback.

## Per-sample signal flow

```text
source[frame, ch]
  × timelineVolume        // node curve, relative to the cue
  × componentVolume
  × masterVolume
  × panGain[ch]          // stereo only
  → route through CuePatch matrix into bus gains
  × patchVolume           // patch submaster
  → map buses through AudioOutputPatch to device channels
  → sum into output[frame, outCh]
  → output protection (max-level clamp, min-level floor)
```

## Pan

Equal-power stereo balance; see [Levels, pan & fades](./levels-and-fades.md). `GetInputPanGain` returns 1 for non-stereo layouts.

## Routing matrix

When a `CuePatch` is present, source channels are combined into patch buses by the matrix coefficients (cells are −60…0 dB in the UI, linear 0…1 in the engine). A new matrix starts as a one-to-one map. Audio input cues have a single mono **Submaster** row.

## Output patch vs direct

| Mode | Behaviour |
|------|-----------|
| **Patch** | Uses patch id/object to map logical outs to device channels by name |
| **Direct** | Writes to the named device stream’s channels without patch object mapping |
| **Neither** | No audible output (assignment incomplete) |

## Multi-cue summing

Each active playback mixes into shared device buffers. Output protection clamps peaks above **Max level** and zeros anything below **Min level**, but there is no compressor or limiter with release; peak management is still operator-side (levels, fewer simultaneous cues, headroom).

## Control interaction

Runtime fades from control components / OSC adjust effective levels on active instances (volume, pan, matrix cells, play rate and pitch). They act on the playing instance only; the programmed component values stay as saved. When several control fades target the same property on one cue, the newest fade takes over.

## Related

- [Signal path](./technical-signal-path.md)  
- [Cue routing matrix](./routing-matrix.md)  
