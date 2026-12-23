---
sidebar_label: Troubleshooting
title: Video troubleshooting
cue2_version: v0.2.0:Heaviside
description: Common video and display problems.
---

# Video troubleshooting

| Problem | Checks |
|---------|--------|
| **Black output** | Target layer set; screen has an output in the Canvas Editor; **Close all displays** and **Blackout** off (Settings → Video/Image); opacity; turn on the test pattern |
| **Output on the wrong display or missing** | Check the screen's **Output** in the Canvas Editor. A display that was unplugged shows **(not found)**; the output reopens when it comes back. **Refresh** re-checks displays. |
| **Wrong place** | Layer rect; screen placement on canvas; expand/stretch mode |
| **Stutter or dropped frames** | Hardware decode **Auto**; fewer simultaneous videos or layers; a faster disk; try another **Decode / present** mode |
| **Corrupt or green picture** | Set **Hardware decode** to **Off** |
| **Colours look different from 0.1** | 0.2 follows the file's colour space. Check on the real projector. |
| **Tearing** | Prefer VSync |
| **Preview poor, output fine** | Preview quality half/quarter — expected |
| **No audio with video** | **Use Audio** ticked; Output patch set; routing matrix; master mute off |
| **Subtitles missing** | Text subtitles only (not bitmap); **Link to Text** ticked and a text component on the cue; subtitle file has the same base name as the video. See [Subtitles](./subtitles.md). |

## Related

- [Output preferences](./output-preferences.md)  
- [Technical decode & present](./technical-decode-and-present.md)  
