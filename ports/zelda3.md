# The Legend of Zelda: A Link to the Past (1991)

**Device:** RG DS Plus — confirmed  
**Category:** Interactive UI  
**Status:** Released  
**Verification:** Hardware-tested (developer)  
**Last reviewed:** 2026-11-29

- Evidence: [project README](https://github.com/Luiz-Wendland/zelda3-rgds#readme), [v1.0.0 release](https://github.com/Luiz-Wendland/zelda3-rgds/releases/tag/v1.0.0)
- Repository: https://github.com/Luiz-Wendland/zelda3-rgds
- Releases / download: https://github.com/Luiz-Wendland/zelda3-rgds/releases
- Screenshot or video: not available

| Field | Value |
| --- | --- |
| Base | `snesrev/zelda3` (via `samyost1/zelda3-android` `dual-screen` and `u/Haseoweasel`'s `Zelda3_RGDS`) |
| Firmware used | Banana OS |
| Version / release | v1.0.0 (2026-11-29) |
| Top screen | Main SNES gameplay (OpenGL ES, optional `zfast-crt` toggle) |
| Bottom screen | 1991 SNES-style HUD: Gear, Items, Overworld/Dungeon Map, Sidebar (counters, Y slot, Magic, Hearts), Settings/Remap |
| Touchscreen | Yes (item equip, tab switching, dungeon floor selection, button remapping) |
| Required original data | Legally obtained US SNES ROM (`zelda3.sfc`) |

## Notes

Built and tested specifically for **Anbernic RG DS Plus on Banana OS**. It has not been tested on other devices or firmwares. No ROM or copyrighted `zelda3_assets.dat` is distributed; the launcher uses the included `zelda3_assets.bps` patch with the user-supplied `zelda3.sfc` ROM.

## Criteria

- [x] Existing game
- [x] Linux, no Android dependency
- [x] Real dual-screen support
- [x] Device support declared by the developer
