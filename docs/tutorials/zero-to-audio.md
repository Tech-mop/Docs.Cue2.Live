---
sidebar_label: Zero to audio
title: Tutorial — Zero to audio
cue2_version: v0.2.0:Heaviside
description: Create a session, add an audio file, assign output, and GO.
---

# Zero to audio

Play a sound file with a single GO.

## What you need

- Cue2 running  
- An audio file (WAV, AIFF, MP3, etc. — anything FFmpeg can decode)  
- A working output device on your machine  

## Steps

### 1. Start a new session

File → **New Session**.

<!-- IMAGE: tutorials/zero-to-audio-01-empty.png
     Caption: Empty cuelist ready for media.
-->
![Empty session](/img/docs/tutorials/zero-to-audio-01-empty.png)

### 2. Add a file

Drag the audio file onto the cuelist (or create a cue, open the **Audio** tab and press **Select File**).

Cue2 creates a cue with an **audio component**, named after the file, and draws its waveform in the **Timeline**.

<!-- IMAGE: tutorials/zero-to-audio-02-drop.gif
     Caption: Drag an audio file from Finder onto the cuelist.
-->
![Dropping an audio file onto the cuelist](/img/docs/tutorials/zero-to-audio-02-drop.gif)

### 3. Assign audio output

Open the **Audio** inspector tab.

1. If you have no patch yet, press **Setup Audio Patches** (or open **Settings → Audio → Audio Output Patch**).  
2. Ensure the destination device is available/open.  
3. In the **Output** menu choose a **patch** (best) or a **Direct Output** device.

Without an assigned output, the cue will not be heard.

### 4. GO

Select the cue and press **Space** (or click GO).

Watch the **active cues** area for progress. Adjust **Vol** in the Audio tab if needed.

<!-- IMAGE: tutorials/zero-to-audio-04-go.gif
     Caption: Press Space / GO — cue appears in Active Cues.
-->
![GO — cue playing in Active Cues](/img/docs/tutorials/zero-to-audio-04-go.gif)

### 5. Stop

Press **Escape** (Stop all) or stop from the active list.

## What you learned

- Dropping media creates a cue with a component  
- Audio needs a patch or direct device  
- GO / Stop all drive transport  

## Next steps

- [Audio cues](../audio/audio-components.md)  
- [Output patches](../audio/output-patches.md)  
- [Audio routing tutorial](./audio-routing.md)  
- [Technical signal path](../audio/technical-signal-path.md)  
