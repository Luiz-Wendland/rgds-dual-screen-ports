# Silent Hill (1999)

**Device:** RG DS Plus
**Category:** Dedicated UI
**Status:** Released
**Verification:** Hardware-tested (developer)
**Last reviewed:** 2026-12-01

- Evidence: [project README](https://github.com/aumVilohm/silent-hill-ds-plus#readme), [1.0 release](https://github.com/aumVilohm/silent-hill-ds-plus/releases)
- Repository: https://github.com/aumVilohm/silent-hill-ds-plus
- Capture: none published separately; the release notes describe the two-screen layout

| Field | Value |
| --- | --- |
| Base | Silent Hill PC Port (`silent-hill-decomp`, pc-port branch) |
| Firmware tested | ROCKNIXDS 1.6.3-plus (ROCKNIX 20261001) |
| Stack | Native ARM64, no emulation |
| Version | 1.0 |
| Top screen | Gameplay |
| Bottom screen | Original inventory, map, options and exit, running live |
| Touchscreen | Yes; Select hands the pad to the bottom screen as well |
| Required original data | North American PS1 disc, SLUS-00707 version 1.1, as BIN/CUE |

## Notes

The world keeps running while the player uses the inventory on the lower screen. The developer reports a steady 30 FPS with the middle performance profile (CPU up to 1608 MHz, GPU up to 600 MHz), without the maximum profile.

## Limitations

Early release: the developer warns that bugs are expected, some of them coming from the Silent Hill PC Port itself. Only the RG DS Plus on ROCKNIXDS 1.6.3-plus is documented.
