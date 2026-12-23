---
sidebar_label: Playback preferences
title: Audio playback preferences
cue2_version: v0.2.0:Heaviside
description: Latency presets, de-click, master volume and mute, output protection and level meters.
---

# Audio playback preferences

These settings live in **Settings → Audio** and are saved with the show (except **Master mute**, which is runtime only). They apply to audio cues, audio input cues and the embedded audio of video cues. See [Settings → Audio](../settings/audio.md) for the page layout.

## Latency preset

Three presets set how much audio Cue2 keeps queued ahead of the device:

| Preset | Target buffer | Low-water | Prefetch | Use it when |
|--------|---------------|-----------|----------|-------------|
| **Prefer low latency** | 50 ms | 25 ms | 400 ms | You need the quickest response (live input, tight sync) and the machine is not heavily loaded. |
| **Balanced** (default) | 100 ms | 50 ms | 800 ms | Most shows. |
| **Prefer stability** | 220 ms | 110 ms | 1400 ms | Many cues at once, or you hear dropouts. |

A cue starts as soon as a short amount of sound is ready: the target buffer plus 50 ms (100 ms, 150 ms or 270 ms for the three presets). Video cues also wait for two pictures. The rest is decoded while the cue plays.

### Ring capacity

Each decoder keeps a ring of decoded sound, sized as:

```text
clamp( max(400, Prefetch × 2, Target buffer × 3) , 400 ms , 10000 ms )
```

For example, Prefer stability → prefetch 1400 ms → a 2800 ms ring.

## Declick ramp

A raised-cosine fade-in, a few milliseconds long, after every start, seek and resume. It stops the click you get when sound starts mid-waveform. Default **8 ms**, range **0–50 ms**. `0` turns it off. Changes apply on the next start or seek.

## Level meters

**Show on active cues** (default on) draws a level meter in the progress row of each playing audio file, video with audio, and audio input.

## Master volume and mute

| Setting | Saved with show | Meaning |
|---------|-----------------|---------|
| **Master volume** | Yes | Gain for all cue audio, in dB. Default 0 dB. |
| **Master mute** | No | Silences all cue audio at once without changing master volume. Also in **View → Mute All Audio**. |

## Output protection

Applied after each cue is mixed:

| Setting | Default | Range | Meaning |
|---------|---------|-------|---------|
| **Max level** | 0 dB | −24 to 0 dB | Peak ceiling. Samples above it are limited. |
| **Min level (silence)** | −90 dB | −120 to −20 dB | Silence floor. Anything quieter becomes digital silence. −120 dB effectively turns this off. |

Several cues still add together on the device, so leave headroom in dense cue stacks.

## Open devices

The bottom of the page lists the playback devices Cue2 has open, with sample rate, bit depth, channel count and device buffer size. **Refresh device list** re-scans.

## Related

- [Technical: decode & buffers](./technical-decode-and-buffers.md)
- [Levels, pan & fades](./levels-and-fades.md)
- [Settings → Audio](../settings/audio.md)
