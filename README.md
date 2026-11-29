# RG DS Dual-Screen Game Ports

A community-maintained catalog of existing games specifically adapted to use both displays of the Anbernic RG DS and RG DS Plus under Linux.

**This is not a general PortMaster compatibility list. Every listed game must have explicit, device-specific dual-screen support documented by its developer.**

The catalog exists to discover, collect and preserve information about ports that were genuinely adapted to two screens. It does not promise that any port will be maintained, tested, or brought to another firmware. Firmware compatibility is recorded only after a real test.

## Inclusion criteria

A project is listed only if all four are true:

1. An **existing game** — not a homebrew originally created for the device.
2. Runs on **Linux**, without depending on an Android runtime.
3. Has **real dual-screen support** — not just the lower display turned off.
4. Support for the **RG DS or RG DS Plus is explicitly declared by the developer**.

One documented exception: **AM2R** is a fan remake, but it is a port of a pre-existing game, not a homebrew created for the RG DS. It stays in the catalog with that caveat.

## Status legend

| Status | Meaning |
| --- | --- |
| Released | A packaged build is published |
| Beta | A pre-release build is published |
| Experimental | The author labels the release as experimental |
| Source only | Source and build scripts only; no published binary |

## Verification levels

| Level | Meaning |
| --- | --- |
| Declared | The developer documents dual-screen support in the project's own material; no hardware test report is linked here |
| Hardware-tested (developer) | The developer reports testing on the device |
| Hardware-tested (community) | Independent confirmation by a third party |

Source baseline for this catalog: **2026-11-28**. No hardware test was performed for this catalog; each entry links to the original source so the claim can be checked.

## Types of dual-screen support

Not every game uses both screens in the same way. All of the categories below are valid, as long as the implementation is intentional and device-specific.

| Category | Definition | Example in this catalog |
| --- | --- | --- |
| Dedicated UI | An independent interface on each screen | Silent Hill |
| Interactive UI | Second screen with controls and interactive elements | Red Alert, Balatro, Slay the Spire, AM2R, GTA III |
| Extended View | The game world spans both displays | Diablo II |
| Hybrid | Switch between a dedicated interface and an extended view | Stardew Valley |

Simple mirroring, a disabled lower display, and generic PortMaster compatibility are out of scope.

## Catalog

| Game | Device | Firmware | Dual-screen feature | Status |
| --- | --- | --- | --- | --- |
| [Silent Hill](ports/silent-hill.md) | RG DS Plus | ROCKNIXDS 1.6.3-plus | Inventory & map | Released |
| [Red Alert](ports/red-alert.md) | RG DS Plus | ROCKNIXDS 1.6.3-plus | Tactical interface | Released |
| [Balatro](ports/balatro.md) | RG DS Plus | Linux (Wayland) | Interactive cards | Released |
| [Stardew Valley](ports/stardew-valley.md) | RG DS Plus | Linux ARM64 (Wayland) | Secondary UI / extended view | Released |
| [Diablo II](ports/diablo-ii.md) | RG DS Plus | Linux/Wayland + PortMaster | Extended view | Released |
| [Slay the Spire](ports/slay-the-spire.md) | RG DS Plus | Linux/Wayland + PortMaster | Interactive cards | Experimental |
| [GTA III](ports/gta-iii.md) | RG DS Plus | ARM64 Linux | HUD & camera | Source only |
| [AM2R](ports/am2r.md) | RG DS | Stock Linux 1.1-261008 | Interactive map | Beta |

One line per entry, with the individual page holding the full details:

| Game | Year | Base | Second screen |
| --- | --- | --- | --- |
| Silent Hill | 1999 | Silent Hill PC Port | Inventory, map and item management |
| Red Alert | 1996 | Vanilla Conquer | Radar and army statistics |
| Balatro | 2024 | LÖVE/Lua | Cards, shop, blinds and buttons |
| Stardew Valley | 2016 | .NET 6 + SMAPI | Inventory, crafting, calendar, map and farm |
| Diablo II | 2000 | notaz ARM 1.13d port | Continuous world across both displays |
| Slay the Spire | 2019 | Java 17 ARM64 | Cards and actions |
| GTA III | 2001 | re3 + librw + SDL2 | Radar, HUD and camera control |
| AM2R | 2016 | GameMaker / AM2R Community Updates | Interactive map and HUD |

## Work in Progress

For projects that have **demonstrated** dual-screen operation on the device but have not published the adaptation yet. A link to the original demonstration is mandatory.

Nothing is listed here yet. BioShock and Super Mario Galaxy were mentioned as possible candidates, but no original demonstration or developer declaration has been verified for this catalog, so they are not entries. Technical potential alone is never enough.

## Excluded

See [`docs/excluded.md`](docs/excluded.md). It records the ports without confirmed dual-screen support (Sonic Mania, Shovel Knight, Timespinner, Bastion, SteamWorld Dig 1 and 2, Braid, Mercenary Kings, Shakedown Hawaii), the Android-dependent Minecraft Bedrock runtime, and the reasons each was left out.

## Evidence standard

Every entry must provide:

- A direct link to the README, release, commit or demonstration where the developer declares dual-screen support — not just the repository root.
- The exact device model and firmware used.
- A last-reviewed date.
- The verification level, distinguishing a developer declaration from a developer hardware test and from an independent community test.
- A screenshot or video showing both screens, when one is available.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full template.

## Firmware compatibility

Compatibility with other firmwares — including BananaOS — is added only after a real test. The current factual status is in [`docs/bananaos.md`](docs/bananaos.md). There is no roadmap and no promise of future ports or tests here.

## Contributing

Pull requests are welcome. Follow [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

Catalog text is [CC BY-SA 4.0](LICENSE.md). Games, ROMs, assets and binaries belong to their respective owners and are not redistributed here.
