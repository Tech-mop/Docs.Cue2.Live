---
sidebar_label: OSC command reference
title: OSC command reference
cue2_version: v0.2.0:Heaviside
description: Built-in OSC commands and hierarchical aliases.
---

# OSC command reference

These are the OSC messages Cue2 understands when the [OSC listener](./osc-listen.md) is on. Addresses are case-sensitive. If you set a **Session name**, put it in front, e.g. `/MyShow/GoNum 12`.

The cue can be given as an OSC argument or as an extra path part: `/GoNum 12` and `/GoNum/12` do the same thing. Commands that look a cue up by number or name act on **every** matching cue.

**Double Go Protection** (Settings → General) also applies to the `/Go…` commands and to [cue OSC triggers](../fundamentals/triggers.md#osc): a second GO inside the protection time is ignored and logged.

Use the **OSC Receive Monitor** on the listener page to check what arrives.

## Input Map defaults

These addresses trigger the same actions as the keyboard shortcuts. They are the factory bindings of the [OSC Input Map](./osc-input-map.md), saved with the show, and you can change or clear them. Built-in commands below are checked first, so an Input Map binding can't take over a built-in address.

| Address | Action |
|---------|--------|
| `/Go` | GO selected / playhead |
| `/StopAll` | Stop all |
| `/PauseAll` | Pause all |
| `/ResumeAll` | Resume all |
| `/SelectAll` | Select all cues |
| `/SelectNext` | Select next cue |
| `/SelectPrevious` | Select previous cue |
| `/Save` | Save session |
| `/Undo` | Undo |
| `/Redo` | Redo |
| `/EditMode` | Enter edit mode (unlock cue editing) |
| `/ShowMode` | Enter show mode (lock cue editing) |

## Selection

| Pattern | Description |
|---------|-------------|
| `/SelectID [id\|/###]` | Select by id |
| `/SelectNum [num\|/###]` | Select by number |
| `/SelectName [name\|/###]` | Select by name |
| `/SelectSelected` | Documents selection scope (no-op) |
| `/Playhead [num\|/###]` | Move playhead to number |
| `/Back` | Select previous cue |

## Cue GO

| Pattern | Description |
|---------|-------------|
| `/GoID …` | GO by id |
| `/GoNum …` | GO by number |
| `/GoName …` | GO by name |
| `/GoSelected` | GO selected cue(s) |

## Cue control

| Pattern | Description |
|---------|-------------|
| `/StopID … [fade]` | Stop by id, with an optional fade time in seconds |
| `/StopNum …` | Stop by number |
| `/StopName …` | Stop by name |
| `/StopSelected [fade]` | Stop selected |
| `/HardStopID\|Num\|Name …` | Hard stop (no fade) |
| `/HardStopSelected` | Hard stop selected |
| `/StopAllHard` | Hard stop all playing |
| `/PauseID\|Num\|Name\|Selected` | Pause |
| `/ResumeID\|Num\|Name\|Selected` | Resume |
| `/StartNowID\|Num\|Name\|Selected` | Skip waits |
| `/TogglePauseSelected` | Toggle pause on selected |

## Seek

| Pattern | Description |
|---------|-------------|
| `/SeekID {id} {sec}` | Absolute seek |
| `/SeekRelID {id} {sec}` | Relative seek |
| `/SeekNum` / `/SeekRelNum …` | By cue number |

## Levels

| Pattern | Description |
|---------|-------------|
| `/VolumeID {id} {0-1} [sec]` | Audio volume with optional fade |
| `/OpacityID {id} {0-1} [sec]` | Video opacity with optional fade |
| `/VolumeNum` / `/OpacityNum …` | By cue number |

## Arm

| Pattern | Description |
|---------|-------------|
| `/ArmID\|Num\|Name\|Selected` | Arm |
| `/DisarmID\|Num\|Name\|Selected` | Disarm |
| `/ToggleArmID\|Selected` | Toggle arm |

## Load (preload)

| Pattern | Description |
|---------|-------------|
| `/LoadID\|Num\|Name\|Selected` | Preload media without GO |
| `/cue/…/load` | Hierarchical alias |

## Layer

| Pattern | Description |
|---------|-------------|
| `/Layer/{id}/pos {x} {y}` | Set layer position |
| `/Layer/{id}/size {w} {h}` | Set layer size |

Locked layers reject changes.

## Queries

| Pattern | Description |
|---------|-------------|
| `/ping` | Reply `/pong` |
| `/playhead` | Reply playhead id/num/name |
| `/active` | Reply active cue ids |
| `/cue/status [id]` | Reply cue status |

## Hierarchical aliases

| Pattern | Description |
|---------|-------------|
| `/cue/by_id/{id}/start\|stop\|…` | By id |
| `/cue/by_num/{num}/start\|stop\|…` | By number |
| `/cue/selected/start\|stop\|…` | Selected |
| `/cue/active/pause\|stop` | All active |

## MIDI

| Pattern | Description |
|---------|-------------|
| `/MidiPanic` | All Notes Off / All Sound Off on every open MIDI output |

## Timecode

An [OSC timecode input](../settings/timecode.md) listens on its own address (default `/timecode`). It is not a built-in command; see the timecode page for the message format.

## Related

- [OSC overview](./osc-overview.md)  
- [OSC Listener](./osc-listen.md)  
