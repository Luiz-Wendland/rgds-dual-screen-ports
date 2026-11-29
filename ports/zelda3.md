# The Legend of Zelda: A Link to the Past (1991)

**Device:** RG DS Plus — confirmed  
**Category:** Interactive UI  
**Status:** Released  
**Verification:** Hardware-tested (developer)  
**Last reviewed:** 2026-11-29

- Evidence: [project README](https://github.com/Luiz-Wendland/zelda3-rgds#readme), [v1.0.1 release](https://github.com/Luiz-Wendland/zelda3-rgds/releases/tag/v1.0.1), [changelog](https://github.com/Luiz-Wendland/zelda3-rgds/blob/main/CHANGELOG.md)
- Repository: https://github.com/Luiz-Wendland/zelda3-rgds
- Releases / download: https://github.com/Luiz-Wendland/zelda3-rgds/releases
- Screenshot or video: [project screenshots](https://github.com/Luiz-Wendland/zelda3-rgds/tree/main/docs/screenshots)

| Field | Value |
| --- | --- |
| Base | `snesrev/zelda3` (via `samyost1/zelda3-android` `dual-screen` and `u/Haseoweasel`'s `Zelda3_RGDS`) |
| Firmware used | Banana OS |
| Version / release | v1.0.1 (2026-11-29) |
| Top screen | Gameplay in 4:3 (OpenGL ES, optional CRT filter) |
| Bottom screen | Touchscreen interface: Gear, Items, overworld/dungeon map, counters, item slot, magic meter, hearts and settings |
| Touchscreen | Yes (item equip, tab switching, dungeon floor selection, button remapping) |
| Required original data | Legally obtained US ROM (`zelda3.sfc`) |

## Notes

Built and tested specifically for **Anbernic RG DS Plus on Banana OS**. It has not been tested on other devices or firmwares. The published build presents the game in 4:3 on the top screen; v1.0.1 removed the widescreen setting. No ROM or copyrighted `zelda3_assets.dat` is distributed; the launcher uses the included `zelda3_assets.bps` patch with the user-supplied `zelda3.sfc` ROM.

## Criteria

- [x] Existing game
- [x] Linux, no Android dependency
- [x] Real dual-screen support
- [x] Device support declared by the developer
