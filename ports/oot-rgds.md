# The Legend of Zelda: Ocarina of Time (1998)

**Device:** RG DS Plus
**Status:** Released
**Verification:** Hardware-tested (developer)
**Last reviewed:** 2026-12-05

Native ARM64 adaptation of Ocarina of Time for the RG DS Plus, derived from the native 3DS port by Andresac90. It brings a dedicated two-screen layout to BananaOS: the adventure is displayed on the upper screen while the lower touchscreen provides the interactive map, status information, item shortcuts and game settings.

- Evidence: [project README](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/README.md#features), [v1.0.0 release](https://github.com/Luiz-Wendland/oot-rgds/releases/tag/v1.0.0), [installation](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/installation.md), [controls](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/controls.md)
- Repository: https://github.com/Luiz-Wendland/oot-rgds
- Capture: [Gameplay](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/gameplay.png), [map and HUD](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/map.png), [full screenshot gallery](https://github.com/Luiz-Wendland/oot-rgds/tree/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots) — the developer documents both screens captured together on RG DS Plus with BananaOS 0.6.0.1.

| Field | Value |
| --- | --- |
| Base | [Andresac90/OOT-64-3DS-Port](https://github.com/Andresac90/OOT-64-3DS-Port), based on [zeldaret/oot](https://github.com/zeldaret/oot) |
| Firmware | BananaOS 0.6.0.1 (tested by the developer) |
| Stack | Native ARM64 Linux, OpenGL ES / Panfrost |
| Version | v1.0.0 (2026-12-05) |
| Top screen | 3D gameplay, adjustable internal resolution and optional frame interpolation |
| Bottom screen | Interactive map, status panel, item shortcuts and settings |
| Touchscreen | Yes: map, item shortcuts and settings navigation/editing |
| Required original data | Legally obtained USA 1.0 N64 ROM (`oot-rgds-plus/baserom.z64`) |

## Screenshots

| Top screen — Kokiri Forest | Bottom screen — map and HUD |
| :---: | :---: |
| [![Top screen — Kokiri Forest](https://raw.githubusercontent.com/Luiz-Wendland/oot-rgds/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/gameplay.png)](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/gameplay.png) | [![Bottom screen — map and HUD](https://raw.githubusercontent.com/Luiz-Wendland/oot-rgds/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/map.png)](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/map.png) |

| First-launch asset preparation | Title screen | Presets |
| :---: | :---: | :---: |
| [![First-launch asset preparation](https://raw.githubusercontent.com/Luiz-Wendland/oot-rgds/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/first-launch.png)](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/first-launch.png) | [![Title screen](https://raw.githubusercontent.com/Luiz-Wendland/oot-rgds/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/title.png)](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/title.png) | [![Presets](https://raw.githubusercontent.com/Luiz-Wendland/oot-rgds/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/presets.png)](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/presets.png) |

The developer documents the gameplay and map as a simultaneous capture of both displays on RG DS Plus running BananaOS 0.6.0.1. Select any image to view it at full size, or browse the [original gallery](https://github.com/Luiz-Wendland/oot-rgds/tree/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots).

## Notes

The original 20 Hz game logic is retained, with 20, 30 and 60 FPS presentation targets. Image presets, button remapping and audio settings are available through the in-game menu. The port uses the native save system.

The v1.0.0 release includes `oot-rgds-prebuilt.zip` and `SHA256SUMS`. Extract the ZIP into BananaOS Ports, keep the supplied launcher and directory names, and add your own USA 1.0 ROM. Assets are prepared on the device at first launch and the generated cache is reused on subsequent launches. No compilation is required by the player.

See the [installation guide](https://github.com/Luiz-Wendland/oot-rgds/blob/main/docs/installation.md) for the exact paths.

## Limitations

First launch, gameplay and settings were tested by the developer on the RG DS Plus with BananaOS 0.6.0.1. Other devices and firmware versions have not been verified. The 60 FPS option is a presentation target, not a guarantee: [historical hardware benchmarks](https://github.com/Luiz-Wendland/oot-rgds/blob/main/docs/performance.md) recorded approximately 59 host swaps/s at 320×240 and lower rates at higher resolutions, especially in Zora's Domain. These earlier measurements are not independent physical panel FPS measurements or certification of full-game performance.

The project documents outstanding redistribution/provenance review. The catalog lists the developer's release, not an independent package audit or legal clearance.
