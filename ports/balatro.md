# Balatro (2024)

**Device:** RG DS Plus
**Status:** Pre-release
**Verification:** Hardware-tested (developer)
**Last reviewed:** 2026-12-01

- Evidence: [project README](https://github.com/LPF970915/Balatro-for-RGDSplus#readme), [R4.5 release](https://github.com/LPF970915/Balatro-for-RGDSplus/releases/tag/r4.5)
- Repository: https://github.com/LPF970915/Balatro-for-RGDSplus
- Capture: [Developer's Bilibili demonstration](https://www.bilibili.com/video/BV1ndet6MERm/) (2026-09-19, R4.4, earlier than catalogued R4.5); page indexed, playback not independently checked. R4.5 notes describe additional real-device screenshots, not linked publicly.

| Field | Value |
| --- | --- |
| Base | LÖVE/Lua |
| Firmware | Not specified |
| Stack | Linux/Wayland, dual 1024×768 panels, gt9xx touch, bundled runtime |
| Version | R4.5, tagged upstream as a pre-release (2026-09-22) |
| Top screen | Blind, chips × mult, round score and round information |
| Bottom screen | Card table, hand, shop, blind selection and main buttons |
| Touchscreen | Yes |
| Required original data | `Balatro.exe` version 1.0.1o (`1.0.1o-FULL`, `1.0.1o` or `PROD_PC_Console`) |

## Notes

The installer extracts the game content from the original executable without running the Windows build, then patches and verifies it. Saves live in `Ports/BalatroDual/saves/`. The project's porting guide records an earlier user confirmation that physical touch worked on the device.

## Limitations

The author states the acceptance work is not equivalent to testing every deck, every mechanic, long-term stability or full physical-touch acceptance. R4.5 is a GitHub pre-release, not a stable line. Only the RGDSplus panel/touch configuration is validated; other devices and firmwares are unsupported.
