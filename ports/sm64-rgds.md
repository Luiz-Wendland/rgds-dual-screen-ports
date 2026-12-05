# Super Mario 64 (1996)

**Device:** RG DS Plus
**Status:** Released (device-test package)
**Verification:** Hardware-tested (developer, partial)
**Last reviewed:** 2026-12-05

- Evidence: [project README](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/README.md#features), [v1.0.0 release](https://github.com/Luiz-Wendland/sm64-rgds/releases/tag/v1.0.0), [installation](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/installation.md), [controls](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/controls.md)
- Repository: https://github.com/Luiz-Wendland/sm64-rgds
- Capture: [Gameplay](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/gameplay.png), [map and HUD](https://github.com/Luiz-Wendland/sm64-rgds/blob/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots/map.png), [full screenshot gallery](https://github.com/Luiz-Wendland/sm64-rgds/tree/df85b92166fd3644fce462152e66673dbff10827/docs/screenshots) — the developer documents both screens captured together on RG DS Plus with BananaOS 0.6.0.1.

| Field | Value |
| --- | --- |
| Base | [GASQBDUV/sm64ex-bananaos](https://github.com/GASQBDUV/sm64ex-bananaos), with [sm64ex-alo](https://github.com/AloUltraExt/sm64ex-alo) and lower-screen artwork/design from [3DS Ultimate](https://github.com/Epic0522/Super-Mario-64-3ds-port---Ultimate) |
| Firmware | BananaOS 0.6.0.1 (tested by the developer) |
| Stack | Native ARM64 Linux, Fast3D / OpenGL ES / Panfrost |
| Version | v1.0.0 (2026-12-05) |
| Top screen | Gameplay |
| Bottom screen | Live level maps (illustrated minimaps with terrain fallback), HUD, music information and settings |
| Touchscreen | Yes: settings navigation and editing |
| Required original data | Legally obtained USA 1.0 N64 ROM (`sm64ex-alo-exp/baserom.us.z64`) |

## Notes

The port retains the original 30 Hz game logic and offers optional interpolated 60 FPS presentation. Extract `sm64-rgds-prebuilt.zip` into BananaOS Ports, preserve the included directory and launcher names, and supply the required ROM. Game assets are prepared locally on first launch; a valid cache is reused. The release provides `SHA256SUMS`.

## Limitations

The developer reports first launch, gameplay and settings on the RG DS Plus with BananaOS 0.6.0.1. [Earlier hardware validation](https://github.com/Luiz-Wendland/sm64-rgds/blob/main/docs/VALIDACAO-RGDS.md) records 59.48–60.00 host swaps/s with both panels active at the title screen at 320×240; this is not a full-game performance result or an independent physical panel FPS measurement. Complete game coverage and sustained performance are not certified. Other devices and firmwares are untested. The package is publicly listed by the developer; the project documentation notes outstanding redistribution/provenance review. The catalog does not independently audit the archive, certify compatibility or host game data.
