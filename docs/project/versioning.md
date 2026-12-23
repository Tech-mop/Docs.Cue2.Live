---
sidebar_label: Versioning
title: Versioning
cue2_version: v0.2.0:Heaviside
description: How Cue2 versions, pre-releases and codenames work.
---

# Versioning

Each Cue2 minor release line has a **codename**. The current line is **0.2 – Heaviside**, released as **0.2.0**. The previous line was 0.1 (StripyHat).

## Version numbers

Cue2 uses semantic versioning: `major.minor.patch`, with an optional pre-release label.

| Example | Meaning |
|---------|---------|
| `0.2.0-rc.1`, `0.2.0-rc.2` | Release candidates of 0.2.0. Feature-complete, for testing before the final release. |
| `0.2.0` | The 0.2.0 release. |
| `0.2.1` | A fix release on the 0.2 line. |

In the app (title bar, **Help → About**, **Settings → Updates**) the full version reads like **`v0.2.0 - Heaviside`**. Release candidates add their label, e.g. `v0.2.0-rc.2 - Heaviside`.

The semantic version (e.g. `0.2.0`) is stamped into every showfile you save (`appVersion`) and is used to compare updates. The showfile **format** has its own number (`formatVersion`), which only changes when the file layout needs migrating. See [Showfile format](../reference/showfile-format.md).

## Pre-releases and updates

Release candidates and other pre-releases are published on GitHub Releases. The in-app updater only offers them if **Include pre-release versions** is ticked in [Updates](../settings/updates.md).

## These docs

Pages are marked **Applies to v0.2.0:Heaviside**, the release they were checked against. Behaviour that changed from 0.1 is called out in the [release notes](../reference/release-notes.md).

| Channel | URL |
|---------|-----|
| Product site | https://www.cue2.live/ |
| Documentation | https://docs.cue2.live/ |
| Source and releases | https://github.com/Tech-mop/Cue2 |

## Related

- [Release notes](../reference/release-notes.md)
- [Contributing](./contributing.md)
