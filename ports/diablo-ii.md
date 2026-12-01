# Diablo II (2000)

**Device:** RG DS Plus
**Category:** Extended View
**Status:** Released
**Verification:** Hardware-tested (developer)
**Last reviewed:** 2026-12-01

- Evidence: [project README](https://github.com/LPF970915/Diablo-II-for-RGDSplus#readme), [RC49 notes](https://github.com/LPF970915/Diablo-II-for-RGDSplus/blob/main/docs/RC49.md)
- Repository: https://github.com/LPF970915/Diablo-II-for-RGDSplus
- Capture: none published separately

| Field | Value |
| --- | --- |
| Base | notaz 1.13d ARM core plus a local adaptation layer |
| Firmware tested | Not specified |
| Stack | Linux/Wayland and PortMaster, bundled Wine/Weston runtimes |
| Version | RC49 (`20261026-player-rc49`), 2026-10-26 |
| Top screen | Upper half of the continuous game world |
| Bottom screen | Lower half of the world, with touch combat, inventory and interaction |
| Touchscreen | Yes, with best-effort filtering of hardware ghost contacts |
| Required original data | Classic enUS 1.14b Diablo II and Lord of Destruction, plus the pinned notaz 1.13d ARM core downloaded separately |

## Notes

The original 10×4 inventory is preserved. RC37 introduced the session-scoped `tpctrl` handoff and a contact filter that requires fresh coordinates, width 25–100 and a 45 ms confirmation. RC49 fixed the frozen-pose sliding after stamina exhaustion, moved walk/run to L3 and replaced the cross-window mouse click with native target interaction.

## Limitations

Not a self-contained native port: it ships offline Wine/Weston components, Windows tooling and a delta over a hash-pinned external core, and keeps the missing `world_probe.so` sources out of scope. RC49 validates the tested actions, not every class, skill or long fight. System-level touch ghosting still affects other apps and games. Pandora PND r4 and self-built 1.14 cores are incompatible.
