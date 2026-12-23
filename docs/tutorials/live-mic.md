---
sidebar_label: Live microphone cue
title: Tutorial — Live microphone cue
cue2_version: v0.2.0:Heaviside
description: Open a microphone through Cue2 for one scene, with fades.
---

# Live microphone cue

Open a mic (for an offstage voice, say) for one scene and fade it out at the end.

## What you need

- A microphone or line input on an audio interface.
- An output patch ([Zero to audio](./zero-to-audio.md)).

## Steps

### 1. Make an input patch

1. Open **Settings → Audio → Audio Input** and press **New patch**. Name it "Offstage mic".
2. Press **Add channel**. Pick the interface as the device and the mic's input as the **channel**.
3. Speak into the mic and check the channel meter. Adjust the **trim** if needed.

### 2. Make the cue

1. Create a cue and name it "Offstage mic on".
2. In the **Audio** tab, open the **Audio Input** menu and choose "Offstage mic".
3. Choose the **Output** patch.
4. Set **Vol** to about −20 dB to start with and a **Fade in** of 2 s.
5. Leave **Duration** blank so the mic stays open until stopped.

### 3. Close it

Create a second cue "Offstage mic off" with a **Stop** control targeting the first cue, and a **Stop fade** of 3 s. Or use a **Fade** control to bring it down without stopping.

### 4. Test

GO the first cue, bring the level up slowly while listening for feedback, then store the level in **Vol**.

## Tips

- Set **Settings → Audio → Latency preset** to **Prefer low latency** to keep the delay down.
- With **Settings → Audio → Level meters** on, the active cues area shows the mic level while it is open.

## Learn more

- [Audio input cues](../audio/audio-input.md)
- [Audio Input settings](../settings/audio-input.md)
- [Control cues](./control-cues.md)
