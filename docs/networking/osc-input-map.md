---
sidebar_label: OSC Input Map
title: OSC Input Map
cue2_version: v0.2.0:Heaviside
description: Choose which OSC address triggers each app action.
---

# OSC Input Map

**Settings → Connections → OSC Listener → OSC Input Map.** Gives each app action (GO, Stop All, Save, Undo…) an OSC address. These are the same actions as the [keyboard shortcuts](../getting-started/keyboard-shortcuts.md). The map is saved with the show.

<!-- IMAGE: networking/osc-input-map.png
     Caption: OSC Input Map rows.
-->
![OSC Input Map](/img/docs/networking/osc-input-map.png)

## Editing

- Type an address into an action's box (e.g. `/Go`) and press Enter. Any arguments on the incoming message are ignored.
- Leave it empty for no OSC.
- **Reset** returns the factory address; **Clear** removes it.
- Addresses are case-sensitive.
- If the listener has a **Session name**, remotes send `/{Session name}/Go`; type just `/Go` here.

## Factory addresses

| Action | Address |
|--------|---------|
| GO | `/Go` |
| Stop all | `/StopAll` |
| Pause all / Resume all | `/PauseAll`, `/ResumeAll` |
| Select all / next / previous | `/SelectAll`, `/SelectNext`, `/SelectPrevious` |
| Save | `/Save` |
| Undo / Redo | `/Undo`, `/Redo` |
| Edit Mode / Show Mode | `/EditMode`, `/ShowMode` |

Other actions (New, Open, Create Cue, Delete, Copy, Paste, Toggle Show Mode…) have no address until you give them one.

Built-in commands are checked before the Input Map, so a binding that uses a built-in address (for example `/GoNum`) never fires.

## Related

- [OSC listener](./osc-listen.md)
- [OSC command reference](./osc-command-reference.md)
