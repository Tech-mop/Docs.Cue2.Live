---
sidebar_label: Cuelist
title: Cuelists and selection
cue2_version: v0.2.0:Heaviside
description: Cuelist tabs, columns, selection, inline editing, reordering and nesting.
---

# Cuelists and selection

A **cuelist** is an ordered list of cues. A show can have **several cuelists**, each on its own tab, plus [button boards](./button-boards.md).

## Cuelist tabs

The tabs above the list are the show's **workspace pages**.

| Action | How |
|--------|-----|
| Add a cuelist or button board | Click the **+** tab and choose **Cuelist** or **Button Board**. |
| Rename a tab | Double-click its name. |
| Close a tab | Click the tab's close button. The last cuelist can't be closed. |
| Move cues to another tab | Drag the cues onto the tab and hold for about a third of a second. The tab opens; drop the cues where you want them. |

A new show starts with one cuelist called **Cue List**. Cue numbers and ids are shared across the whole show, so [control cues](../control/control-components.md), OSC and triggers can target a cue on any tab.

## What each row shows

Each row is one cue:

| Column | Meaning |
|--------|---------|
| Colour strip | The cue's colour. Nested cues show their parents' colours too. |
| Drag handle | Grab here to reorder. |
| Expand arrow | On groups: show or hide children. |
| Status | Problems such as a missing file show here. |
| **Number** | The cue number. |
| **Name** | The cue name. |
| **Pre-Wait** | Delay before the cue's content starts. |
| **Duration** | Length of the cue, including children. |
| **Post-Wait** | Delay before the next cue when continuing or following. |
| **↳** | Continue mode: blank, auto-continue (→) or auto-follow (↳). |

While a cue plays, its row shows progress.

A cue with **Memo** ticked shows its notes across the row instead of these columns. Use memos as headings or reminders in the list.

<!-- IMAGE: fundamentals/cuelist-columns.png
     Caption: Cuelist header and several cue rows.
     Shot: Mix of armed/disarmed and one nested group.
-->
![Cuelist columns](/img/docs/fundamentals/cuelist-columns.png)

### Column widths and size

- Drag the grips in the header to resize the **Number** column and the time columns. **Name** takes the remaining space.
- **Settings → General → Cue List Scale** (Small, Medium, Large) changes row height and text size in the list only.
- Alternate rows are shaded to make long lists easier to read.

## Editing in the list

Double-click a cue's **number**, **name**, **pre-wait** or **post-wait** to edit it in place. Press Enter to confirm or Escape to cancel. Double-click a memo row to edit its text. These edits are locked in [Show Mode](./show-mode.md).

## Selection

| Action | Result |
|--------|--------|
| Click | Select one cue. It becomes the **standby cue** for GO. |
| Ctrl+click (⌘+click on macOS) | Add or remove a cue from the selection. |
| Shift+click | Select a range. |
| Click and drag across rows (not on the drag handle) | Box-select. Hold Ctrl (⌘) to add to the selection. |
| Up / Down | Select the previous or next cue. |
| Ctrl+A | Select all visible cues. Cues inside collapsed groups are not included. |
| Click empty space | Clear the selection. |

The **last-selected** cue is shown in the inspector. With **Multi-edit cues** on (Settings → General), inspector changes apply to every selected cue that has that field.

Selection changes can be undone.

## Adding cues

- The **+** button at the top of the list adds a cue below the selection.
- **Edit → Create Cue** (Ctrl+N).
- Drop media files or folders onto the list. See [Importing media](./importing-media.md).
- Paste, duplicate, or add from the [library](./library.md).

With **Select new cues** on (Settings → General), new cues become the selection.

## Right-click menu

Right-click a cue for **Cut**, **Copy**, **Paste**, **Duplicate**, **Delete**, **Group** and **Create Cue**. In Show Mode only **Copy** is offered.

## Reordering and nesting

Drag a cue by its handle. A label next to the pointer tells you what will happen:

| Label | Result |
|-------|--------|
| **Reorder above / below: name** | Places the cues before or after that cue at the same level. |
| **… and child of: name** | Places them at that position inside a group. |
| **Make child of: name** | Drops them inside that cue, making it a group. |
| **Reorder at end (top level)** | Places them at the end of the list. |
| **Move to: tab name** | Moves them to another cuelist or button board. |
| **Cannot reorder here** | The drop is not allowed (for example, into the cue's own children). |

The list scrolls by itself when you drag near the top or bottom. The mouse wheel and trackpad also scroll while you drag.

Groups can be nested up to 256 levels deep. See [Groups](./groups.md).

## Status markers

A cue may show a marker for problems such as a missing file or no output. Fix it in the inspector and the marker clears. See [Armed & status](../reference/armed-and-status.md).

## Related

- [Button boards](./button-boards.md)
- [Groups](./groups.md)
- [Importing media](./importing-media.md)
- [General settings](../settings/general.md)
