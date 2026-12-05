# The Legend of Zelda: A Link to the Past (1991)

**Device:** RG DS Plus
**Status:** Released
**Verification:** Hardware-tested (developer)
**Last reviewed:** 2026-12-01

- Evidence: [project README](https://github.com/Luiz-Wendland/zelda3-rgds#readme), [v1.0.1 release](https://github.com/Luiz-Wendland/zelda3-rgds/releases/tag/v1.0.1), [changelog](https://github.com/Luiz-Wendland/zelda3-rgds/blob/main/CHANGELOG.md)
- Repository: https://github.com/Luiz-Wendland/zelda3-rgds
- Capture: [Gameplay](https://github.com/Luiz-Wendland/zelda3-rgds/blob/main/docs/screenshots/gameplay.png), [map](https://github.com/Luiz-Wendland/zelda3-rgds/blob/main/docs/screenshots/map.png), [full screenshot gallery](https://github.com/Luiz-Wendland/zelda3-rgds/tree/main/docs/screenshots) — developer documents capture on RG DS Plus with BananaOS.

| Field | Value |
| --- | --- |
| Base | `snesrev/zelda3`, via `samyost1/zelda3-android` (`dual-screen`) and `u/Haseoweasel`'s `Zelda3_RGDS` |
| Firmware | BananaOS |
| Stack | Native ARM64, OpenGL ES |
| Version | v1.0.1 (2026-11-29) |
| Top screen | Gameplay in 4:3, optional CRT filter |
| Bottom screen | Items, overworld and dungeon maps, counters, item slot, magic meter, hearts and settings |
| Touchscreen | Yes: item equip, tab switching, dungeon floor selection and button remapping |
| Required original data | Legally obtained US ROM (`zelda3.sfc`) |

## Notes

The launcher applies the included `zelda3_assets.bps` patch to the user's own ROM; no ROM or `zelda3_assets.dat` is redistributed. v1.0.1 removed the widescreen setting, so the published build presents the game in 4:3.

## Limitations

Built and tested only for the RG DS Plus on BananaOS; other devices and firmwares are untested.
