---
sidebar_class_name: hidden
unlisted: true
title: Image checklist
cue2_version: v0.2.0:Heaviside
description: Maintainer list of documentation screenshots to capture.
---

import Head from '@docusaurus/Head';

<Head>
  <meta name="robots" content="noindex, nofollow" />
</Head>

# Image checklist

Screenshots and GIFs for the v0.2.0 (Heaviside) docs. Files go under `static/img/docs/` at the paths below. Keep filenames stable so links don't break.

- **Still** = PNG. **GIF** = short screen recording of a UI action (keep it under ~10 s and ~2 MB, crop to the panel).
- New images are referenced from an HTML comment on the page (`<!-- IMAGE: … TODO: capture … -->`). When you add the file, replace the comment's TODO line with an image embed, e.g. `![Caption](/img/docs/path.png)`.
- For a sized embed in MDX use `<img src="/img/docs/…" alt="…" style={{maxWidth: '100%'}} />` (style must be a JSX object).
- Capture with the default **Cue2** theme at 100 % UI scale, a tidy demo show, and Edit Mode unless noted.

## 1. Existing images that are out of date (re-capture, same path)

All of these were captured in 0.1 (StripyHat). They are still embedded because the layout is broadly the same, but they no longer match 0.2.

| ID | Path under `static/img/docs/` | Embedded on | Still/GIF | What has changed / what to show |
|----|-------------------------------|-------------|-----------|---------------------------------|
| MW-01 | `fundamentals/main-window-annotated.png` | fundamentals/main-window | Still | 0.2 main window: cuelist workspace tabs (with a button board tab and **+**), Show Mode switch, active cues area with pause/skip buttons, connection status lights, inspector on the right with the new tab set. Labels optional. |
| MW-02 | `fundamentals/inspector-tabs.png` | fundamentals/inspector | Still | Tab strip now reads Library, Timeline, Audio, **Visual**, Text, Connection, Control, with content dots. Shell inspector panel visible. |
| CL-01 | `fundamentals/cuelist-columns.png` | fundamentals/cuelist | Still | 0.2 column header and a few cues, including a group, an auto-continue (→) and an auto-follow (↳) cue, and a disarmed cue. |
| AUD-01 | `audio/waveform-inspector.png` | audio/audio-components | Still | 0.2 Audio tab: file row, Rate/Pitch/Keep Pitch, Output menu with **Setup Audio Patches**, routing matrix and the new timeline with nodes. |
| AUD-02 | `audio/output-patch-matrix.png` | audio/output-patches (and comment on settings/audio-output-patch) | Still | Settings → Audio → Audio Output Patch in 0.2. |
| AUD-03 | `audio/cue-routing-matrix.png` | audio/routing-matrix | Still | Cue routing matrix in the 0.2 Audio tab. |
| VID-01 | `video/canvas-editor.png` | video/canvas-screens-layers, settings/canvas-editor | Still | 0.2 Canvas Editor: stage with two screens and two layers, Screens panel showing Output, Keep Aspect, Canvas Position, Display Offset, Transparent, Test Pattern; Target layers list with Lock and ↑/↓. |
| NET-01 | `networking/osc-listen.png` | networking/osc-listen | Still | Settings → Connections → OSC Listener: UDP/TCP ports, session name prefix, Reply, Push playhead, allowlist and the OSC Receive Monitor. |
| NET-02 | `networking/osc-input-map.png` | networking/osc-input-map | Still | 0.2 OSC Input Map rows with factory addresses. |
| SET-01 | `settings/settings-tree.png` | settings/index | Still | 0.2 Settings tree: General, Audio (Audio Output Patch, Audio Input), Video/Image (Canvas Editor), Connections (Timecode), Cue Defaults (Audio, Video and Text Defaults), Cue2 Preferences (Theme, Input Map, Updates), with Store / Recall Settings. |
| GS-02 | `getting-started/first-time.png` | getting-started/install | Still | 0.2 first-run window (language and preferences). |
| T-AUD-01 | `tutorials/zero-to-audio-01-empty.png` | tutorials/zero-to-audio | Still | Empty 0.2 session. |
| T-AUD-02 | `tutorials/zero-to-audio-02-drop.gif` | tutorials/zero-to-audio | GIF | Drag an audio file onto the cuelist in 0.2 (drop popup if it appears). |
| T-AUD-04 | `tutorials/zero-to-audio-04-go.gif` | tutorials/zero-to-audio | GIF | GO, cue appears in active cues with progress and level meter. |
| T-VID-01 | `tutorials/zero-to-video-01-canvas.png` | tutorials/zero-to-video | Still | 0.2 Canvas Editor with one screen and one layer. |
| T-VID-02 | `tutorials/zero-to-video-02-cue.png` | tutorials/zero-to-video | Still | **Visual** tab (not "Video") with Target Layer set. |
| T-TXT-01 | `tutorials/zero-to-text-01.png` | tutorials/zero-to-text | Still | 0.2 Text tab with Fade in/out curves, Font, Out, BG and Preview. |
| T-AUD-R-01 | `tutorials/audio-routing-01.png` | tutorials/audio-routing | Still | Patch and cue matrix in 0.2. |
| T-AUD-R-02 | `tutorials/audio-routing-expand.gif` | tutorials/audio-routing | GIF | Expanding the cue routing matrix in 0.2. |
| T-CTL-01 | `tutorials/control-cues-01.png` | tutorials/control-cues | Still | 0.2 Control tab with **Add control:** buttons and a Stop card targeting a cue. |
| T-BKP-01 | `tutorials/media-backup-01.png` | tutorials/media-backup | Still | Show folder with Audio, Video, Images, Backups and Waveforms folders. Check; may still be fine. |

## 2. New images needed

Each is marked on its page with an HTML comment placeholder.

| ID | Path under `static/img/docs/` | Page | Still/GIF | What it should show |
|----|-------------------------------|------|-----------|---------------------|
| AUD-TL-01 | `audio/timeline-nodes.gif` | audio/timeline | GIF | Click to add a node, drag it, turn Continue off and tick Loop; loop bracket with ∞ appears. Zoom with Ctrl+scroll. |
| SET-AIN-01 | `settings/audio-input-patch.png` | settings/audio-input, audio/audio-input | Still | Audio Input page: a patch with two channels, device/channel pickers, trims, submaster trim and live meters. |
| FUN-BB-01 | `fundamentals/button-board.png` | fundamentals/button-boards | Still | A button board tab with a coloured grid of cues, one playing. |
| FUN-IMP-01 | `fundamentals/file-drop-popup.png` | fundamentals/importing-media | Still | The popup shown when dropping several files or a folder. |
| FUN-LIB-01 | `fundamentals/library-inspector.png` | fundamentals/library | Still | Library tab: folders, search, Save to Library…, Insert mode menu. |
| FUN-TL-01 | `fundamentals/timeline-inspector.png` | fundamentals/inspector | GIF | Timeline tab: play from playhead, nudge with arrow keys, zoom with the slider and Ctrl+scroll. |
| FUN-TRG-01 | `fundamentals/shell-triggers.png` | fundamentals/triggers | Still | Shell inspector Triggers section with Hotkey, Clock, MIDI (with Capture), OSC and Timecode rows. |
| SET-GEN-01 | `settings/general.png` | settings/general | Still | General page: Interface, Playback, Media and Editing sections. |
| SET-VID-01 | `settings/video-image.png` | settings/video-output | Still | Video/Image page: Close all displays, Blackout, background, Decode/present, Hardware decode, Preview quality, VSync. |
| SET-PREF-01 | `settings/cue2-preferences.png` | settings/cue2-preferences | Still | Cue2 Preferences: startup, language, UI scaling, autosave/backup/undo, log depth, Reset User Data. |
| SET-THM-01 | `settings/theme.png` | settings/theme | Still | Theme page with the theme menu open (Cue2, Dark, Light, Neon) and the High/Low colour pickers. |
| SET-UPD-01 | `settings/updates.png` | settings/updates | Still | Updates page showing an available release with Skip / Download / Install and Restart. |
| SET-TC-01 | `settings/timecode.png` | settings/timecode | Still | Timecode page with an LTC input and an Internal output: Rate, Hdr, Status columns and the clock cards. |
| NET-OSC-01 | `networking/osc-connections.png` | networking/osc-connections | Still | OSC Connections: a connection row (Name, Xport, Interface, Destination, Port), Test send and the send monitor. |
| CTL-CMP-01 | `control/control-cues.png` | control/control-components | Still | Control tab with **Add control:** buttons, a Fade card and a Stop card targeting another cue. |
| CTL-FADE-01 | `control/fade-control.gif` | control/fades | GIF | A Fade card set to −60 dB over 3 s; GO the playing cue, then the fade cue, showing the level dropping. |
| CTL-DVMP-01 | `control/devamp.gif` | control/devamp | GIF | A cue looping a timeline region, then GO on a Devamp cue; the loop finishes its pass and plays out. |
| CTL-TC-01 | `control/timecode-card.png` | control/timecode-control | Still | Connection tab with a Timecode card set to Play Duration. |
| VID-INS-01 | `video/video-inspector.png` | video/video-components | Still | Visual tab: file row, Target Layer, Expand/Stretch, Use Audio, Captions row, timeline. |
| VID-TXT-01 | `video/text-inspector.png` | video/text-overlays | Still | Text tab: content, typography row (Font, H/V, Size, Col, Pad, Out, Wrap, BG) and Preview. |

## 3. Nice to have (no placeholder yet)

| Path under `static/img/docs/` | Page | Still/GIF | What it should show |
|-------------------------------|------|-----------|---------------------|
| `fundamentals/show-mode.gif` | fundamentals/show-mode | GIF | Toggling Show Mode with Ctrl+Shift+E and the editing panels locking. |
| `video/subtitles-captions.png` | video/subtitles | Still | Captions row with Link to Text ticked, and captions on the output. |
| `tutorials/live-mic.png` | tutorials/live-mic | Still | An audio input cue in the Audio tab with an input patch chosen. |
| `tutorials/timecode-chase.png` | tutorials/timecode-chase | Still | A cue's Timecode trigger and the clock card running. |
