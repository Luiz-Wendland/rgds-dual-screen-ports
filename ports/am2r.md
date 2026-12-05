# Another Metroid 2 Remake — AM2R (2016)

**Device:** RG DS (original)
**Status:** Beta
**Verification:** Hardware-tested (developer, earlier build)
**Last reviewed:** 2026-12-01

- Evidence: [project README, compatibility table](https://github.com/PatchDev-AM2ARM/AM2ARM#compatibility), [1.6.3 Beta 1 release](https://github.com/PatchDev-AM2ARM/AM2ARM/releases/tag/v1.6.3)
- Repository: https://github.com/PatchDev-AM2ARM/AM2ARM
- Capture: No public capture specifically demonstrating the original RG DS running the Linux dual-screen edition was located; Android demonstrations do not establish Linux behavior.

| Field | Value |
| --- | --- |
| Base | GameMaker, AM2R Community Updates 1.5.5 |
| Firmware | Stock Linux 1.1-261008 |
| Stack | Native ARM64; the launcher rebuilds the game from the user's ZIP |
| Version | 1.6.3 Beta 1 (Linux launcher) |
| Top screen | Gameplay |
| Bottom screen | Interactive map and HUD |
| Touchscreen | Map navigation and zoom |
| Required original data | Original Windows AM2R 1.1 ZIP (`AM2R_11.zip`) |

## Notes

Included with a caveat: AM2R is a fan remake, but it is a port of a pre-existing game, not homebrew created for the RG DS. The upstream compatibility table lists the original RG DS on stock Linux 1.1-261008 as verified for fresh installation of both editions, controls, sound, touch and standard vibration.

## Limitations

Upstream states that the RG DS Plus and newer ARM64 variants still need their own firmware checks, and that Dual Screen on ROCKNIX 20261101 is unverified. Beta 1 itself was checked on a BATLEXP G350 and a TrimUI Brick; the original RG DS entry describes an earlier launcher or game check, not a rerun of Beta 1 on that device.
