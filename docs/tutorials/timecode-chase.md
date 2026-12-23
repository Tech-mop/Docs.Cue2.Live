---
sidebar_label: Timecode-triggered cues
title: Tutorial — Fire cues from timecode
cue2_version: v0.2.0:Heaviside
description: Fire cues at set times from an internal clock or incoming MTC/LTC.
---

# Fire cues from timecode

Run a sequence of cues at exact times, from Cue2's own clock or from timecode sent by another system (a lighting desk, a playback rig, a click track).

## Steps

### 1. Add a clock

1. Open **Settings → Connections → Timecode** and switch on **Enable Timecode**.
2. Either:
   - **Use Cue2's own clock:** under **Add output:** choose **Internal**. Set the **Rate** (e.g. 25 fps).
   - **Follow another system:** under **Add input:** choose **MIDI Timecode** and pick the MIDI port, or **Linear Timecode** and pick the audio device and channel. Set the **Rate** to match the sender.
3. Name the clock, e.g. "Show TC".

### 2. Add timecode triggers

For each cue that should fire at a time:

1. Select the cue. In the Shell inspector find **Triggers → Timecode**.
2. Tick it, choose "Show TC" as the clock and type the time, e.g. `1:00:00` for 1 minute.

### 3. Start the clock

- **Internal clock:** make a cue with a **Timecode** connection (Connection tab → `Timecode - Show TC`) set to **Play** with **Set time** `0`. GO it.
- **Incoming timecode:** start the sending system. The clock card in Settings shows the time and status.

Each cue fires when the clock reaches its time. Rewinding and playing through a time fires it again.

## Tips

- When incoming timecode locks part way through the show, earlier times are not all fired at once; only times the clock actually runs through fire.
- To send the same clock to other gear, add an **MTC**, **LTC** or **OSC** output and drive it with Timecode cues instead of an Internal one.

## Learn more

- [Timecode settings](../settings/timecode.md)
- [Timecode control](../control/timecode-control.md)
- [Triggers](../fundamentals/triggers.md#timecode)
