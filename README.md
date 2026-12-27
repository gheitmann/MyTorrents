# MyTorrents

MyTorrents plugin for MediaPortal 1.39 (x86 and x64).

Ported to **MediaPortal 1.39** and built for **x86 and x64**. The plugin assembly is
AnyCPU, so the same DLL runs in both clients.

## Installation

Ready-made package: `dist/MyTorrents-1.3.83.0.mpe1` - install it from MediaPortal Configuration via
*Extensions -> File -> Install package*.

## Building

Requirements: Visual Studio Build Tools (MSBuild) and a MediaPortal 1.39
installation (`C:\Program Files\Team MediaPortal\MediaPortal` for the 64-bit
client, the x86 installation path for the 32-bit client).

```
msbuild src/AzureusEngine/AzureusEngine.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU ^
  /p:MediaPortalInstallPath="C:\Program Files\Team MediaPortal\MediaPortal\"
```

## Status

* builds against MediaPortal 1.39 (Release) with 0 errors
* window 5678 previously verified rendering in the x64 MediaPortal 1.39 test client
* package with 31 files passes release preflight and portable client start smoke test

Origin and licence: see `NOTICE.md`.

## Skins

The package ships only the plugin payload and no `%Skin%` files. The maintained
MediaPortal 1.39 skins carry this plugin's layouts and media.

<!-- final-verification-screenshots -->
## Screenshots

Curated fullscreen screenshots from the MediaPortal 1.39 end-to-end verification (MyTorrents, x64, 1920x1080, seeded test data):

| Skin | View | Screenshot |
| --- | --- | --- |
| Apollo | Interaction state | ![MyTorrents - Apollo - Interaction state](docs/screenshots/x64-Apollo-interact-02.png) |
| Apollo | Main window | ![MyTorrents - Apollo - Main window](docs/screenshots/x64-Apollo-main-01.png) |
| Ares | Interaction state | ![MyTorrents - Ares - Interaction state](docs/screenshots/x64-Ares-interact-02.png) |
| Ares | Main window | ![MyTorrents - Ares - Main window](docs/screenshots/x64-Ares-main-01.png) |
