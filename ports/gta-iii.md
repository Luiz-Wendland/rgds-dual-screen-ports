# Grand Theft Auto III (2001)

**Device:** RG DS Plus
**Category:** Interactive UI
**Status:** Source only — not catalogued
**Verification:** Declared
**Last reviewed:** 2026-12-01

- Evidence: [project README](https://github.com/lualiliu/REGTA-RGDSPLUSPort-Complete#readme)
- Repository: https://github.com/lualiliu/REGTA-RGDSPLUSPort-Complete
- Releases: none published (checked 2026-12-01)
- Capture: none

| Field | Value |
| --- | --- |
| Base | re3, librw and SDL2 |
| Firmware tested | Not specified |
| Stack | ARM64 Linux |
| Version | Not stated by the developer |
| Top screen | Game world |
| Bottom screen | Radar, HUD and camera control |
| Touchscreen | Camera movement |
| Required original data | PC copy of GTA III |

## Notes

The tree carries RG DS Plus build and deploy scripts (`scripts/build-rgds.sh`, `scripts/deploy-rgds.sh`) and reuses an adaptation first written for the Nintendo 3DS. Of the three games in the repository, only GTA III is marked for the RG DS Plus; the Linux preview is a 2048×768 single window.

## Why it is not in the catalog

There is device-specific code but no published binary, no gameplay report and no dual-screen demonstration. Build scripts are not evidence that the game runs. The page stays as a record of the check; it moves into the catalog only if a release or a hardware report appears.
