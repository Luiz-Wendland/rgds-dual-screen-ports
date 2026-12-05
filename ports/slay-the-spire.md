# Slay the Spire (2019)

**Device:** RG DS Plus
**Status:** Experimental
**Verification:** Hardware-tested (developer, partial)
**Last reviewed:** 2026-12-01

- Evidence: [project README](https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus#readme), [20260924-02 release notes](https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus/blob/main/docs/RELEASE_20260924-02.md), [acceptance ledger](https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus/blob/main/docs/RGDSPLUS_ACCEPTANCE_MATRIX.zh-CN.md)
- Repository: https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus
- Capture: [Developer's Bilibili preview](https://www.bilibili.com/video/BV1bJhh6UEUE/) (2026-09-21, before the catalogued release); page indexed, playback not independently checked.

| Field | Value |
| --- | --- |
| Base | Java 17 ARM64, PortMaster environment |
| Firmware | Not specified |
| Stack | Linux/Wayland, dual 1024×768 panels, bundled Java 17 and Weston |
| Version | Test build (package baseline `20260924-02`) |
| Top screen | Combat, map, characters, merchants and main cutscenes |
| Bottom screen | Hand and action area; menu pages (tutorial, rewards, shop, map, deck, relics, potions, settings) are split between the screens |
| Touchscreen | Yes, on device-local coordinates; aiming precision reported as too strict |
| Required original data | `desktop-1.0.jar` from the Steam/PC release |

## Notes

The first launch generates a patched JAR and texture cache from the original JAR; later launches reuse them. The offline runtime ships with the package, so PortMaster is not asked to download dependencies. The 20260924-02 notes record an isolated fresh install on the device that reached the dual-screen new-save screen, then a restart reusing the cache. The acceptance ledger adds two user sessions of three fights each, where aiming felt too strict when raising the finger.

## Limitations

Still a test release: the full run, most mechanics, other firmware builds and long-term stability are unvalidated, and the aiming curve was revised after user feedback without a new physical-touch report. The device checks cover installation, the two-screen layout, cache reuse and short combat sessions, not a complete playthrough.
