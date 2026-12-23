---
sidebar_label: FAQ
title: FAQ
cue2_version: v0.2.0:Heaviside
description: Short answers to common questions.
---

# FAQ

### Why is there no sound?

Check the cue's **Output** (a patch or device), that the device is open in **Settings → Audio → Open devices**, the master volume and **Mute all outputs**, the cue's volume and routing matrix, and that the cue is armed. See [Audio troubleshooting](../audio/troubleshooting.md).

### Why is the output black?

Check the cue's target layer, that its screen has an output in the Canvas Editor, that **Close all displays** and **Blackout** (Settings → Video/Image) are off, and the opacity. Turn on the canvas **Test Pattern** to check the screens.

### Can one cue play audio and video together?

Yes — add both components to the same shell.

### Does undo affect playback?

No. Undo restores document state only.

### Are keyboard shortcuts saved in the show?

No. They are a [Cue2 Preference](../settings/cue2-preferences.md) on this computer. Per-cue hotkeys, and the OSC and MIDI Input Maps, **are** saved in the show.

### How do I make a show portable?

Enable media backup and copy the whole show folder. See [Media backup](../tutorials/media-backup.md).

### What media formats does Cue2 support?

File dialogs and drag-and-drop accept a wide set of **extensions** (audio, video, still image). Decode is via **FFmpeg**, so the real codec must be present in the bundled libraries. Full lists and caveats:

- [Audio formats & metadata](../audio/formats-and-metadata.md)
- [Video formats & images](../video/formats-and-images.md)

Always test show-critical media on the playback machine with the same Cue2 build.

### Why don't MIDI devices appear?

Add the port in **Settings → Connections → MIDI**, switch on **Enable MIDI**, and check the startup error dialog or log for a MIDI load error. On Linux, install ALSA (`libasound2` / `libasound2t64`). Device names are per machine — reselect after moving a show. See [MIDI overview](../networking/midi-overview.md).

### Can I fire cues from timecode?

Yes. Add a timecode input in [Settings → Timecode](../settings/timecode.md) and give cues a [timecode trigger](../fundamentals/triggers.md#timecode).

### Can I run sound effects from a grid of buttons?

Yes, use a [button board](../fundamentals/button-boards.md).

### Can I use a live microphone?

Yes, with an [audio input cue](../audio/audio-input.md).

### How do I stop people editing during the show?

Turn on [Show Mode](../fundamentals/show-mode.md).

### Where is the OSC list?

[OSC command reference](../networking/osc-command-reference.md).
