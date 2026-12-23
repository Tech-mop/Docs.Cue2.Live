---
sidebar_label: Seek
title: Seek controls
cue2_version: v0.2.0:Heaviside
description: Jump playing audio or video on another cue to a time.
---

# Seek controls

A **Seek** control jumps the **playing** audio and video of its target cue to a new time.

| Setting | What it does |
|---------|--------------|
| **Mode** | **Absolute**: go to this time in the media. **Relative**: move forward (`+`) or back (`−`) from where it is now. |
| **Time** | The time, e.g. `1:30.000` or `90`. |

Only cues with audio or video (or groups that contain them) can be targets. Seeking a group seeks its children along the group's timeline. If the target isn't playing, a warning is written to the log.

You can also seek with OSC: `/SeekID`, `/SeekRelID`, `/SeekNum` and `/SeekRelNum`. See the [OSC command reference](../networking/osc-command-reference.md#seek).

## Related

- [Control components](./control-components.md)
- [Audio timeline](../audio/timeline.md)
