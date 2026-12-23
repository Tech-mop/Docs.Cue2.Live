---
sidebar_label: Technical — Decode & buffers
title: Technical — Decode and buffers
cue2_version: v0.2.0:Heaviside
description: Prefetch, ring sizing, fill thresholds, and underruns.
---

# Technical — Decode and buffers

## Streaming or in memory

| Cue | How it is read |
|-----|----------------|
| Plain play-through (no loop, one play, no in/out point, one region) | Streamed from disk through a bounded ring. Starts fastest, uses least memory. Switches to the in-memory copy on the first seek. |
| Loops, repeats, in/out points or timeline regions | Sample-accurate in-memory copy, so loop points are exact. |
| Frame-based codecs (MP3, AAC, …) | Fully decoded into memory where size allows, so seeks and loops do not drift. |

## Prefetch and start

After open or seek, the decoder primes up to **PrefetchMs** of PCM (mode-dependent: 400 / 800 / 1400 ms). A cue does not wait for all of it: it starts once **StartPrefetchMs** is ready (`min(PrefetchMs, TargetBufferMs + 50)`, so 100 / 150 / 270 ms), and the rest fills while it plays. Open, seek and the first fill happen on a worker thread, never on the interface thread.

| Mode | PrefetchMs | StartPrefetchMs |
|------|-----------|-----------------|
| Prefer low latency | 400 | 100 |
| Balanced | 800 | 150 |
| Prefer stability | 1400 | 270 |

[Preload standby cue](../settings/general.md#media) opens the next cue's media before GO, so GO only has to start it.

## Ring sizing formula

```text
RecommendedRingMs = clamp(
  max(400, PrefetchMs * 2, TargetBufferMs * 3),
  400,
  10_000
)
```

| Mode | Prefetch | Target | Recommended ring |
|------|----------|--------|------------------|
| Prefer low latency | 400 | 50 | max(400, 800, 150) → **800 ms** |
| Balanced | 800 | 100 | max(400, 1600, 300) → **1600 ms** |
| Prefer stability | 1400 | 220 | max(400, 2800, 660) → **2800 ms** |

## Fill loop mental model

```text
loop:
  if sdl_queued_ms < LowWaterMs:
      mix frames from ring into sdl until ~TargetBufferMs queued
  sleep / wait for callback cadence
```

If the ring cannot supply samples (decode too slow, disk stall, CPU spike), the SDL queue drains → **underrun**.

## De-click ramp

On start/seek, a raised-cosine ramp of **DeclickRampMs** (0 disables) suppresses clicks from discontinuous PCM. This is orthogonal to fade-in duration on the component.

## Memory clean-up

Large decoded buffers are released in batches on a background worker. Clean-up waits while video is playing (up to a minute) and until cues have finished starting, so it does not cause stutters or slow down GO.

## Waveform generation

Waveform peaks are generated asynchronously (`MediaEngine` single-flight jobs, limited concurrency) for UI only. Files with more than 8 audio channels (for example multitrack Dante, MADI or Ambisonics recordings) skip the waveform and log a warning; playback is not affected. A cue with no waveform shows a blank envelope, with its nodes and fades still drawn, rather than the previous cue's waveform. They are stripped from undo snapshots and regenerated on demand after restore.

## Failure modes

| Symptom | Likely stage |
|---------|----------------|
| Silence, no error | No device/patch; muted master; volume 0 |
| Startup media failure | FFmpeg natives missing |
| Crackles under load | Target buffer too small; raise stability |
| Delay after GO | Large prefetch + large device buffer; or pre-wait |
| Seek click | De-click 0 with discontinuous content |

## Related

- [Signal path](./technical-signal-path.md)  
- [Playback preferences](./playback-preferences.md)  
