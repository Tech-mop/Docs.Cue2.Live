---
sidebar_label: Technical — Signal path
title: Technical — Audio signal path
cue2_version: v0.2.0:Heaviside
description: End-to-end audio pipeline from file to device.
---

# Technical — Audio signal path

## Goals

Document the real path samples take in Cue2 so systems engineers can reason about latency, load, and failure modes.

## Non-goals

This is not a C# API reference. Class names are anchors for maintainers reading the open-source tree.

## Pipeline overview

```mermaid
flowchart TB
  File[Media file on disk] --> ME[MediaEngine / FFmpeg link]
  ME --> DEC[AudioSourceDecoder]
  DEC --> RING[PCM ring buffer]
  RING --> RP[Timeline regions + rate/pitch processor]
  RP --> FILL[Playback worker / device fill]
  FILL --> MIX[AudioMixMatrix.Mix]
  MIX --> SDL[SDL3 audio stream]
  SDL --> HW[Hardware device]

  Prefs[AudioLatencyMode + Declick + Master] -.-> FILL
  Prefs -.-> MIX
  Comp[Timeline volume · Volume · Pan · CuePatch] -.-> MIX
  Prot[Output protection max/min] -.-> SDL
  Patch[AudioOutputPatch / Direct] -.-> MIX
```

## Stages

### 1. Library load

At startup, `MediaEngine` dynamically loads FFmpeg shared libraries (`avutil`, `avcodec`, `avformat`, `swresample`, `swscale`) from platform-specific native paths. Failure here disables decode for the session.

### 2. Decode

`AudioSourceDecoder` (FFmpeg) produces interleaved float PCM for the assigned stream at the file's own sample rate and channel count.

- **Plain play-through cues** (no loop, one play, no in or out point, a single region) stream from disk. They start sooner and use far less memory. The first time you seek one, it switches to the in-memory copy.
- **Cues with loops, in/out points, repeats or timeline regions** use a sample-accurate in-memory copy from the start, so loops are seamless. Frame-based codecs such as MP3 and AAC are fully decoded into memory (within size limits) so loop points do not drift.

Open, seek and the first fill run on a worker thread in one trip. A cue starts once `StartPrefetchMs` (target buffer + 50 ms) is ready; the rest of the prefetch fills while it plays.

### 3. Timeline, rate and pitch

Timeline regions (loops and play counts) are applied as the file is read. `AudioRatePitchProcessor` then applies play rate and pitch:

- **Keep Pitch off:** cubic resampling by rate × pitch, so speed and pitch change together (like tape).
- **Keep Pitch on:** WSOLA time-stretch for rate, then resampling for any extra pitch, so duration follows the rate only.

Timeline volume, rate and pitch curves are evaluated from an immutable snapshot of the nodes, so editing nodes on a playing cue is safe.

### 4. Ring buffer

`PcmRingBuffer` holds decoded audio ahead of the device. Capacity follows [recommended ring ms](./playback-preferences.md). Producers (decode) and consumers (fill) coordinate so Prefer stability does not overflow a too-small ring.

### 5. Mix

For each fill quantum, `AudioMixMatrix.Mix`:

1. Clears the output buffer for the device stream.  
2. Applies **master × component volume**.  
3. Applies **equal-power pan** when `inChannels == 2`.  
4. Applies the **cue routing matrix**.  
5. Applies the **patch submaster** and **patch device mapping**, or direct routing.  
6. Applies **output protection**: the max-level peak clamp and the min-level silence floor.

Multiple active cues sum into shared device streams. Each playback runs on its own worker thread, so many playing cues do not slow down the start of the next one.

### 6. Present

SDL streams maintain a **target queue depth** (`TargetBufferMs`). When queued audio falls below **low-water** (`LowWaterMs`), the fill path refills from the ring. Underruns produce glitches — raise latency mode or reduce CPU contention.

### 7. Embedded video audio

Video components with embedded audio reuse the same present tuning and mix rules via the video playback audio path (`IAudioPlayback` implementers). The video's picture follows a smoothed audio clock.

### 8. Audio input

`ActiveAudioInputPlayback` captures every channel of the cue's input patch (after channel and patch trims), sums them to a mono submaster, and mixes that through the cue routing matrix like any other source.

### 9. Linear Timecode output

LTC outputs are generated in Cue2 and mixed onto one channel of a chosen playback device. Sharing that device with cue audio can interrupt the timecode stream; Settings shows a ⚠ when this happens.

## Latency budget (conceptual)

```text
decode prefetch  +  ring slack  +  SDL target buffer  +  device/OS buffer
```

Cue2 exposes the middle terms via latency mode; OS/device buffers are outside the app.

## Related modules

| Concern | Source areas |
|---------|----------------|
| Mix math | `src/Media/Audio/AudioMixMatrix.cs` |
| Ring | `src/Media/Audio/PcmRingBuffer.cs` |
| Tuning | `src/Domain/Settings/AudioPlaybackPrefs.cs` |
| Rate and pitch | `src/Media/Audio/AudioRatePitchProcessor.cs` |
| Timeline | `src/Domain/Cues/MediaTimeline.cs`, `src/Domain/Playback/ActiveAudioPlayback.Regions.cs` |
| Live input | `src/Domain/Playback/ActiveAudioInputPlayback.cs`, `src/Services/AudioDevices.InputCapture.cs` |
| Playback | `src/Domain/Playback/ActiveAudioPlayback.cs` |
| Devices | `src/Services/AudioDevices.cs` |

## Related

- [Decode & buffers](./technical-decode-and-buffers.md)  
- [Mixing engine](./technical-mixing.md)  
