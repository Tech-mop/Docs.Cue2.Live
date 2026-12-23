---
sidebar_label: Groups
title: Groups and hierarchy
cue2_version: v0.2.0:Heaviside
description: Nesting cues under group shells.
---

# Groups and hierarchy

## What is a group?

A **group** is a cue shell whose **child cues** nest underneath it in the cuelist. Groups organise large lists, roll up duration, and collapse detail you do not need mid-show.

```text
1.0  Open
2.0  Act I group          ← parent shell
  2.1  Lights fade
  2.2  Music in
  2.3  Video look
3.0  Interval
```

## Creating a group

1. Select one or more cues.  
2. **Edit → Group Selected** (default Ctrl+G).  
3. Cue2 inserts a new group shell at the anchor position and reparents the selection.

Dragging a cue onto the middle of another cue (**Make child of**) also makes a group. Dropping several files or folders can wrap them in one group or keep the folder tree as groups. See [Importing media](./importing-media.md).

Groups can be nested up to **256** levels deep.

## Expand and collapse

| Action | Default shortcut |
|--------|------------------|
| Expand one layer | `=` |
| Collapse one layer | `-` |
| Expand / collapse all | `.` |

Collapsed groups hide nested shells in the list without deleting them.

## Duration

A parent's duration includes its children: the parent lasts until its longest-running child (including that child's pre-wait) has finished. The Timeline inspector tab shows exactly how a group's children line up.

## Playing a group

GO on a group starts the group's own components, then starts its children when the group's content begins. Children with continue or follow chain to their next sibling inside the group.

[Preload standby cue](../settings/general.md#media) does not preload groups with more than 16 cues.

## Solo inside groups

A cue with **Solo** set stops other playing cues when it starts, but never its own parent group or its own sequence. See [Cues](./cues.md#solo).

## Nesting and sequences

**Continue / Follow** chain to the **next sibling at the same nesting level**, not into or out of arbitrary parents automatically. Design sequences with hierarchy in mind. See [Cue sequences](./cue-sequences.md).

## Related

- [Groups tutorial](../tutorials/groups-and-nesting.md)
- [Cuelist](./cuelist.md)
