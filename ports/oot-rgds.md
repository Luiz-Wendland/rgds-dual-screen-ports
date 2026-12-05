# The Legend of Zelda: Ocarina of Time (1998)

**Device:** RG DS Plus
**Status:** Released (device-test package)
**Verification:** Hardware-tested (developer, partial)
**Last reviewed:** 2026-12-05

- Evidence: [project README](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/README.md#features), [v1.0.0 release](https://github.com/Luiz-Wendland/oot-rgds/releases/tag/v1.0.0), [installation](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/installation.md), [controls](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/controls.md)
- Repository: https://github.com/Luiz-Wendland/oot-rgds
- Capture: [Gameplay](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/gameplay.png), [map and HUD](https://github.com/Luiz-Wendland/oot-rgds/blob/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots/map.png), [full screenshot gallery](https://github.com/Luiz-Wendland/oot-rgds/tree/d84d4b1365e6672efda7fa32f743d7375d8f4798/docs/screenshots) — the developer documents both screens captured together on RG DS Plus with BananaOS 0.6.0.1.

| Field | Value |
| --- | --- |
| Base | [Andresac90/OOT-64-3DS-Port](https://github.com/Andresac90/OOT-64-3DS-Port), based on [zeldaret/oot](https://github.com/zeldaret/oot) |
| Firmware | BananaOS 0.6.0.1 (tested by the developer) |
| Stack | Native ARM64 Linux, OpenGL ES / Panfrost |
| Version | v1.0.0 (2026-12-05) |
| Top screen | Gameplay |
| Bottom screen | Interactive map, status panel, item shortcuts and settings |
| Touchscreen | Yes: map, item shortcuts and settings navigation/editing |
| Required original data | Legally obtained USA 1.0 N64 ROM (`oot-rgds-plus/baserom.z64`) |

## Notes

The native port retains the original 20 Hz game logic and offers 20, 30 and 60 FPS presentation targets through frame interpolation. Extract `oot-rgds-prebuilt.zip` into BananaOS Ports, preserve the included directory and launcher names, and supply the required ROM. Game assets are prepared locally on first launch; a valid cache is reused. The release provides `SHA256SUMS`.

## Limitations

The developer reports first launch, gameplay and settings on the RG DS Plus with BananaOS 0.6.0.1. Complete game coverage and sustained 60 FPS have not been established. [Historical performance measurements](https://github.com/Luiz-Wendland/oot-rgds/blob/main/docs/performance.md) report host swaps, not independently measured panel FPS; heavier scenes and higher internal resolutions can reduce presentation rates. Other devices and firmwares are untested. The package is publicly listed by the developer; the project documentation notes outstanding redistribution/provenance review. The catalog does not independently audit the archive, certify compatibility or host game data.
