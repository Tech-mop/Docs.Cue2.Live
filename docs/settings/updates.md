---
sidebar_label: Updates
title: Updates
cue2_version: v0.2.0:Heaviside
description: Check for, download and install new versions of Cue2.
---

# Updates

**Settings → Cue2 Preferences → Updates**, or **Help → Check for Updates…**. Cue2 checks the project's GitHub Releases for a newer version.

<!-- IMAGE: settings/updates.png
     Caption: Updates page showing an available release.
     TODO: capture (see docs/meta/image-checklist.md, SET-UPD-01)
-->

## The page

| Item | What it shows or does |
|------|----------------------|
| **This version** | The version you are running, e.g. `v0.2.0 - Heaviside`. |
| **Last checked**, **Status**, **Latest release** | Result of the last check. |
| **Release notes** | Notes for the latest release, after a check. |
| **Check for updates when Cue2 starts** | On by default. Automatic checks happen at most every 12 hours. |
| **Include pre-release versions** | Off by default. Turn on to be offered release candidates and other test builds. |
| **Check Now** | Checks straight away. |
| **Open release page** | Opens the release in your browser. |
| **Skip this version** | Stops offering this release. A later one will still be offered. |
| **Download** / **Cancel download** | Downloads the release for your system and checks it is intact. |
| **Install and Restart** | Closes Cue2 (asking you to save first), installs the update and starts the new version. |

When an update is available, a notice appears in the footer. Click it to open this page.

## Installing safely

- **Install and Restart** is not available in [Show Mode](../fundamentals/show-mode.md) or while a show is still loading. Leave Show Mode first.
- Never update during a show or tech. Update afterwards, then open your show and check it before the next performance.
- You can always download a release from the release page and install it by hand instead.

## Related

- [Install](../getting-started/install.md)
- [Release notes](../reference/release-notes.md)
- [Versioning](../project/versioning.md)
