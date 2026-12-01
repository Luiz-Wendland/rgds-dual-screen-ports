# Slay the Spire (2019)

**Device:** RG DS Plus
**Category:** Interactive UI
**Status:** Experimental
**Verification:** Declared
**Last reviewed:** 2026-12-01

- Evidence: [project README](https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus#readme), [releases](https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus/releases)
- Repository: https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus
- Capture: none published separately

| Field | Value |
| --- | --- |
| Base | Java 17 ARM64, PortMaster environment |
| Firmware tested | Not specified |
| Stack | Linux/Wayland, dual 1024×768 panels, bundled Java 17 and Weston |
| Version | Test build (package baseline `20260924-02`) |
| Top screen | Combat, map, characters, merchants and main cutscenes |
| Bottom screen | Hand and action area; menu pages (tutorial, rewards, shop, map, deck, relics, potions, settings) are split between the screens |
| Touchscreen | Yes, on device-local coordinates; precision not yet accepted |
| Required original data | `desktop-1.0.jar` from the Steam/PC release |

## Notes

The first launch generates a patched JAR and texture cache from the original JAR; later launches reuse them. The offline runtime ships with the package, so PortMaster is not asked to download dependencies.

## Limitations

The author labels it a test release: the full run, all mechanics, physical-touch precision, other firmware builds and long-term stability are not yet validated. Software injection, replay and screenshots do not replace real touch testing.
