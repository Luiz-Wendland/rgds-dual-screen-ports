# Super Mario 64 (1996)

**Device:** RG DS Plus
**Status:** Released
**Verification:** Hardware-tested (developer)
**Last reviewed:** 2026-12-05

Native ARM64 adaptation of Super Mario 64 for the RG DS Plus, building on GASQBDUV's original BananaOS dual-screen port. The upper display presents the original 3D platforming gameplay; the lower display adds live level maps, the HUD, music information and a touchscreen settings interface.

- Evidence: [project README](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/README.md#features), [v1.0.0 release](https://github.com/Luiz-Wendland/sm64-rgds/releases/tag/v1.0.0), [installation](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/installation.md), [controls](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/controls.md)
- Repository: https://github.com/Luiz-Wendland/sm64-rgds
- Capture: [Gameplay](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/gameplay.png), [map and HUD](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/map.png), [full screenshot gallery](https://github.com/Luiz-Wendland/sm64-rgds/tree/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots) — the developer documents both screens captured together on RG DS Plus with BananaOS 0.6.0.1.

| Field | Value |
| --- | --- |
| Base | [GASQBDUV/sm64ex-bananaos](https://github.com/GASQBDUV/sm64ex-bananaos), with [sm64ex-alo](https://github.com/AloUltraExt/sm64ex-alo) and lower-screen artwork/design from [3DS Ultimate](https://github.com/Epic0522/Super-Mario-64-3ds-port---Ultimate) |
| Firmware | BananaOS 0.6.0.1 (tested by the developer) |
| Stack | Native ARM64 Linux, Fast3D / OpenGL ES / Panfrost |
| Version | v1.0.0 (2026-12-05) |
| Top screen | 3D gameplay, adjustable internal resolution and optional 60 FPS interpolation |
| Bottom screen | Live level maps (illustrated minimaps with terrain fallback), HUD, music information and settings |
| Touchscreen | Yes: settings navigation and editing |
| Required original data | Legally obtained USA 1.0 N64 ROM (`sm64ex-alo-exp/baserom.us.z64`) |

## Screenshots

| Top screen — Castle Grounds | Bottom screen — minimap and HUD |
| :---: | :---: |
| [![Top screen — Castle Grounds](https://raw.githubusercontent.com/Luiz-Wendland/sm64-rgds/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/gameplay.png)](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/gameplay.png) | [![Bottom screen — minimap and HUD](https://raw.githubusercontent.com/Luiz-Wendland/sm64-rgds/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/map.png)](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/map.png) |

| Presets | Audio settings |
| :---: | :---: |
| [![Presets](https://raw.githubusercontent.com/Luiz-Wendland/sm64-rgds/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/presets.png)](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/presets.png) | [![Audio settings](https://raw.githubusercontent.com/Luiz-Wendland/sm64-rgds/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/audio.png)](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/audio.png) |

The developer documents the gameplay and map as a simultaneous capture of both displays on RG DS Plus running BananaOS 0.6.0.1. Select any image to view it at full size, or browse the [original gallery](https://github.com/Luiz-Wendland/sm64-rgds/tree/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots).

## Notes

The port retains the original 30 Hz game logic while offering interpolated 60 FPS presentation. Illustrated level maps are supported alongside a terrain-map fallback. Image presets, button remapping, audio settings and the original save system are preserved.

The v1.0.0 release includes `sm64-rgds-prebuilt.zip` and `SHA256SUMS`. Extract the ZIP into BananaOS Ports, keep the supplied launcher and directory names, and add your own USA 1.0 ROM. Assets are prepared on the device at first launch and the generated cache is reused on subsequent launches. No compilation is required by the player.

See the [installation guide](https://github.com/Luiz-Wendland/sm64-rgds/blob/main/docs/installation.md) for the exact paths.

## Limitations

First launch, gameplay and settings were tested by the developer on the RG DS Plus with BananaOS 0.6.0.1. Other devices and firmware versions have not been verified. [Earlier hardware validation](https://github.com/Luiz-Wendland/sm64-rgds/blob/main/docs/VALIDACAO-RGDS.md) recorded 59.48–60.00 host swaps/s at the title screen at 320×240 with both displays active. That supports the native presentation approach, but does not establish locked 60 FPS throughout every level or independent physical panel FPS.

The project documents outstanding redistribution/provenance review. The catalog lists the developer's release, not an independent package audit or legal clearance.
