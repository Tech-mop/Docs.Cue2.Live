---
sidebar_label: Building from source
title: Building from source
cue2_version: v0.2.0:Heaviside
description: High-level notes for compiling Cue2.
---

# Building from source

Cue2 targets **Godot 4.7.1 Mono** with a C# project (`Cue2.csproj`).

## Typical steps

1. Install Godot 4.7.1 **.NET** build and a compatible .NET 8 SDK.  
2. Clone the application repository.  
3. Ensure platform natives are present under `bin/{win64,winarm64,macos,linux64,linuxarm64}/`:
   - **FFmpeg** shared libraries (decode)
   - **SDL 3** (`SDL3.dll` / `libSDL3.dylib` / `libSDL3.so`), the patched 3.4.2 build with 64-channel audio
   - **RtMidi** (`rtmidi.dll` / `librtmidi.dylib` / `librtmidi.so`)
   - Rebuild them with `python tools/build-sdl-natives.py` and `python tools/build-rtmidi-natives.py` (and `tools/build-ffmpeg-macos.sh` on macOS) if they are missing  
4. Open the project in Godot or build with `dotnet build`.  
5. For exports, copy natives after Godot export using `tools/copy-natives-for-export.ps1` or `tools/copy-natives-for-export.sh`. Godot does not embed FFmpeg, SDL or RtMidi into the binary.
6. To export every platform at once, `python tools/export-all.py` runs each preset, copies natives and writes the archives plus `latest.json` for the updater.

The version number and codename come from `Version.cs` in the app repository. See `tools/README.md` there for full detail.

## Related

- [System requirements](../getting-started/system-requirements.md)  
- [Licensing](../getting-started/licensing.md)  
