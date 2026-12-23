---
sidebar_label: Playback & transport
title: Active cues and transport
cue2_version: v0.2.0:Heaviside
description: GO, the standby cue, Stop, Pause, Resume, preloading, seeking, solo and the active cues area.
---

# Active cues and transport

## GO

**GO** starts the **standby cue**: the selected cue, shown in the GO header.

1. If the cue is disarmed it does not play; the playhead moves to the next cue.
2. The cue's pre-wait runs.
3. Its components start (audio, video, text, OSC, MIDI, control, timecode).
4. Its children start, if it is a group.
5. Auto-continue or auto-follow starts the next cue as set.
6. The playhead moves to the next cue after the sequence.

GO is on **Space**, the header **GO** button and **Playback → GO**. It can also come from OSC, MIDI and the input maps.

If several cues are selected, GO starts them all. A cue inside a selected group is started by its group, not twice.

### Double Go Protection

**Settings → General → Double Go Protection** blocks a second GO for a set time (up to 30 s) after each GO that started something. This stops an accidental double tap from skipping a cue. `0` turns it off (the default). It applies to GO from the header button, the **GO** keyboard shortcut (including the same action sent from the MIDI or OSC Input Map), [OSC GO commands](../networking/osc-command-reference.md) and [OSC cue triggers](./triggers.md#osc). It does **not** apply to cue hotkeys, clock, MIDI or timecode triggers, or to pressing a cue on a [button board](./button-boards.md). [Control cues](../control/control-components.md) that GO other cues are never blocked. Blocked GOs are noted in the log.

GO is also blocked while a show is loading.

### Preload standby cue

**Settings → General → Preload standby cue** opens the media of the standby cue before you press GO, hidden and silent, so GO starts it straight away:

| Option | When it preloads |
|--------|------------------|
| **Edit and show mode** | Always |
| **Show mode only** (default) | Only in [Show Mode](./show-mode.md) |
| **Off** | Never; media opens at GO |

Groups with more than 16 cues in total are not preloaded. Preloading pauses briefly while other video is starting or when the computer is struggling, so it never makes a running cue stutter.

## Stop

| Action | What happens |
|--------|--------------|
| **Stop All** (Escape) | Fades out every active cue over the **Stop Fade Out** time (default 2.5 s). |
| **Stop All again** while fading | Cuts everything at once. |
| Stop on one cue | Use the stop button on its row in the active cues area. |

A cue that is stopped while still fading in fades out smoothly from where it got to.

## Pause and resume

**Pause All** (`[`) and **Resume All** (`]`) pause and resume every active cue. Pause and Resume [controls](../control/control-components.md) and OSC can pause one cue.

## Solo

A cue's **Solo** setting (Shell inspector) stops other cues when it starts:

| Solo | Stops |
|------|-------|
| **Off** (default) | Nothing |
| **Stop all** | Every other playing cue in the show |
| **Stop current list** | Other playing cues from the same cuelist or button board |

Solo uses the session stop fade. It never stops the cue's own sequence or its parent group.

## Only one active instance

By default, GOing a cue that is already playing starts a second copy. Tick **Only one active instance** in the Shell inspector to stop the old copy first.

## Start Now

**Start Now** makes a waiting cue (in a pre-wait or in a continue/follow lead-in) start its content at once. It is available as a [control](../control/control-components.md) and over OSC.

## Load

**Load** prepares a cue's media without starting it, like a manual preload. It is available over [OSC](../networking/osc-command-reference.md).

## Seek

Seek moves a playing audio or video cue to another time. Use a [Seek control](../control/seek.md), OSC, the progress bar in the active cues area, or drag the ruler in the inspector's [timeline](../audio/timeline.md).

## Devamp

**Devamp** releases a looping cue after its current pass. It is done with a Devamp control in a cue; see [Devamp](../control/devamp.md).

## The active cues area

Every cue that is waiting, playing or paused has a row here:

- the cue name, elapsed time and time remaining,
- a progress bar for each component; drag it to seek,
- a level meter for audio, when **Settings → Audio → Level meters** is on,
- **Pre-Wait**, **Post-Wait** and **Continue** timers for cues that are waiting, each with a **pause** button and a **skip** button (skip starts the next stage now),
- **pause/resume** and **stop** buttons for the cue itself.

This area shows live state and is not part of undo.

## Related

- [Cue sequences](./cue-sequences.md)
- [Show Mode](./show-mode.md)
- [Control cues](../control/control-components.md)
- [OSC command reference](../networking/osc-command-reference.md)
