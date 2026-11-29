# Balatro (2024)

**Device:** RG DS Plus — confirmed  
**Category:** Interactive UI  
**Status:** Released  
**Verification:** Hardware-tested (developer)  
**Last reviewed:** 2026-11-28

- Evidence: [project README](https://github.com/LPF970915/Balatro-for-RGDSplus#readme), [releases](https://github.com/LPF970915/Balatro-for-RGDSplus/releases)
- Repository: https://github.com/LPF970915/Balatro-for-RGDSplus
- Releases / download: https://github.com/LPF970915/Balatro-for-RGDSplus/releases
- Screenshot or video: see the evidence links; no separate capture was compiled here

| Field | Value |
| --- | --- |
| Base | LÖVE/Lua |
| Firmware used | Linux with Wayland |
| Version / release | Documented revision R4.5 |
| Top screen | Score, multipliers and round information |
| Bottom screen | Cards, shop, blinds and buttons |
| Touchscreen | Yes |
| Required original data | Original `Balatro.exe`, version 1.0.1o |

## Notes

The installer extracts resources from the original executable without running the Windows game. The developer documents regression tests, save checks and visual tests on real hardware.

## Criteria

- [x] Existing game
- [x] Linux, no Android dependency
- [x] Real dual-screen support
- [x] Device support declared by the developer
