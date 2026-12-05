# Stardew Valley (2016)

**Device:** RG DS Plus
**Status:** Released
**Verification:** Hardware-tested (developer, partial)
**Last reviewed:** 2026-12-01

- Evidence: [project README](https://github.com/LPF970915/Stardew-Valley-for-RGDSplus#readme), [20261019-01 release notes](https://github.com/LPF970915/Stardew-Valley-for-RGDSplus/blob/main/docs/RELEASE_20261019-01.zh-CN.md)
- Repository: https://github.com/LPF970915/Stardew-Valley-for-RGDSplus
- Capture: Ten real-device captures are reported in the release notes but not linked. [Reported developer release video on Bilibili](https://www.bilibili.com/video/BV1mUpU6VEJD) (2026-10-15, earlier release; [source identifying the video](https://post.smzdm.com/p/ae6q6x9q/)); direct access could not be verified. The repository's port thumbnail shows only one game view and is not dual-screen evidence.

| Field | Value |
| --- | --- |
| Base | .NET 6 (6.0.32) and SMAPI 4.5.2 |
| Firmware | Not specified |
| Stack | ARM64 Linux/Wayland, dual 1024×768 panels |
| Version | Release 20261019-01; game 1.6.15.24356 |
| Top screen | Game world |
| Bottom screen | Inventory, crafting, quests, relationships, map, farm, machines, bundles, calendar and settings |
| Touchscreen | Not documented |
| Required original data | Windows Steam mainline Stardew Valley 1.6.15.24356, imported with `steam-import/Import Steam Assets.cmd` |

## Notes

The default is a continuous world across both panels; Select switches the lower panel to the secondary-page mode. Saves, mods and imported game files stay on the card.

## Limitations

The 20261019-01 notes report ten real-device capture checks of the fishing overlay across two display modes, UI scales of 75–150% and world scale 75–100%. The same session found an out-of-memory fault on the device, which this update does not fix. Cast-to-catch input, real saves, NPC shops and mod combinations still need manual validation, and other game versions and firmwares are unsupported.
