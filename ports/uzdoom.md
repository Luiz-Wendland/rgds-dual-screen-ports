# Doom / Doom II — UZDoom (1993 / 1994)

**Device:** RG DS Plus
**Status:** Released
**Verification:** Hardware-tested (developer)
**Last reviewed:** 2026-12-05

- Evidence: [v1.1.1 README](https://github.com/GASQBDUV/uzdoom-bananaos/blob/v1.1.1/README.md), [v1.1.1 release](https://github.com/GASQBDUV/uzdoom-bananaos/releases/tag/v1.1.1), [technical notes and device measurements](https://github.com/GASQBDUV/uzdoom-bananaos/blob/v1.1.1/docs/HOW-IT-WORKS.md)
- Repository: https://github.com/GASQBDUV/uzdoom-bananaos
- Capture: No public dual-screen capture located in the reviewed repository, releases, issues or public search results; the technical notes document device measurements, not visual evidence.

| Field | Value |
| --- | --- |
| Base | UZDoom (GZDoom-derived source port) |
| Firmware | BananaOS 0.5.0.1 (tested by the developer) |
| Stack | Native ARM64 Linux, OpenGL ES, SDL/KMSDRM, libdrm, PortMaster Doom Engines |
| Version | 1.1.1 (2026-11-03) |
| Top screen | Full-screen gameplay without the status bar |
| Bottom screen | Engine-drawn automap and status bar, including compatible mod HUDs |
| Touchscreen | Not supported |
| Required original data | None for the included Doom shareware and Freedoom; legally owned IWADs such as `doom.wad` or `doom2.wad` for full commercial games |

## Notes

This is an alternative native Doom source port, not an Android binary or a console emulator. The Linux build adapts the upstream second-display code to direct DRM output instead of Android surfaces. It uses a GPU blit to the lower panel, with a read-back fallback. The ZIP includes the PortMaster Doom Engines picker, and commercial IWADs must be supplied by the user in `roms/ports/doomengines/iwads/` or `roms/ports/UZDoom/iwads/`.

## Limitations

The developer estimates 45–60 FPS in original maps, with lower performance in demanding modern maps. By default, the top picture renders at 85% resolution and the bottom panel at half resolution, capped at 20 updates per second. The lower panel has no touch input. Other devices and firmware versions are not tested by the author. The included Crispy Doom and GZDoom entries are not claimed to have the same dual-screen support as UZDoom; their controls are less tuned. A completely fresh SD card was not tested. Back up existing Doom Engines files before installation because files with matching names are replaced.
