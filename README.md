# RG DS Dual-Screen Game Ports

Catalog of existing Linux games adapted to use both screens of the Anbernic RG DS and RG DS Plus. Each entry links to the developer's project; this repo hosts no ports, ROMs or binaries.

A game is listed only when it is an existing game (not homebrew made for the device), runs on Linux, and the developer explicitly declares real dual-screen support for the RG DS or RG DS Plus, with distinct content on each display. Simple mirroring and a disabled lower screen do not count. An adaptation that runs an Android game binary through a compatibility layer falls outside the catalog, even when it runs on Linux. AM2R is included as a port of an existing game, with that caveat. A project with neither a published build nor a demonstration of running on the device stays out of the catalog.

## Catalog

Grouped by device. Evidence links, install requirements and limitations are on each game's page.

### RG DS Plus

| Game | Firmware | Second screen | State | Download |
| --- | --- | --- | --- | --- |
| **[Silent Hill](ports/silent-hill.md)** | ROCKNIXDS 1.6.3-plus | Live inventory and map | Released · hardware-tested | [Release](https://github.com/aumVilohm/silent-hill-ds-plus/releases) |
| **[Red Alert](ports/red-alert.md)** | ROCKNIXDS 1.6.3-plus (required) | Battlefield and construction | Released · declared | [Release](https://github.com/aumVilohm/red-alert-ds-plus/releases) |
| **[Balatro](ports/balatro.md)** | Not specified ¹ | Card table, hand, shop, buttons | Pre-release · hardware-tested | [Release](https://github.com/LPF970915/Balatro-for-RGDSplus/releases) |
| **[Stardew Valley](ports/stardew-valley.md)** | Not specified ¹ | Inventory, crafting, map, quests, farm | Released · hardware-tested (partial) | [Release](https://github.com/LPF970915/Stardew-Valley-for-RGDSplus/releases) |
| **[Diablo II](ports/diablo-ii.md)** | Not specified ¹ | Continuous world across both panels | Released · hardware-tested | [Release](https://github.com/LPF970915/Diablo-II-for-RGDSplus/releases) |
| **[Slay the Spire](ports/slay-the-spire.md)** | Not specified ¹ | Hand and action area | Experimental · hardware-tested (partial) | [Build](https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus/releases) |
| **[The Legend of Zelda: A Link to the Past](ports/zelda3.md)** | BananaOS | Items, map, counters, hearts, settings | Released · hardware-tested | [Release](https://github.com/Luiz-Wendland/zelda3-rgds/releases) |
| **[The Legend of Zelda: Ocarina of Time](ports/oot-rgds.md)** | BananaOS 0.6.0.1 | Interactive map, status HUD, touch item shortcuts, settings | Released · hardware-tested | [Release](https://github.com/Luiz-Wendland/oot-rgds/releases/tag/v1.0.0) |
| **[Super Mario 64](ports/sm64-rgds.md)** | BananaOS 0.6.0.1 | Illustrated level maps, player marker, HUD, music, settings | Released · hardware-tested | [Release](https://github.com/Luiz-Wendland/sm64-rgds/releases/tag/v1.0.0) |
| **[The Ultimate Doom — Doom DS Plus](ports/doom-ds-plus.md)** | BananaOS 0.6.0.1 | Automap, original HUD, touch weapon selection | Released · hardware-tested | [Release](https://github.com/itsmeikorka/Doom-DS-Plus/releases/tag/v1.0.0) |
| **[Doom / Doom II — UZDoom](ports/uzdoom.md)** | BananaOS 0.5.0.1 | Engine-drawn automap and status bar | Released · hardware-tested | [Release](https://github.com/GASQBDUV/uzdoom-bananaos/releases/tag/v1.1.1) |

### RG DS (original)

| Game | Firmware | Second screen | State | Download |
| --- | --- | --- | --- | --- |
| **[AM2R](ports/am2r.md)** | Stock Linux 1.1-261008 | Interactive map and HUD (touch) | Beta · hardware-tested (earlier build) | [Beta](https://github.com/PatchDev-AM2ARM/AM2ARM/releases) |

¹ The developer documents the stack (Linux/Wayland on the dual 1024×768 panels) but not an exact firmware build.

`State` is the author's release label plus the evidence behind it: `declared` means documented by the developer with no linked hardware report; `hardware-tested` means the developer reports testing on the device; `(partial)` or `(earlier build)` indicate specifically limited evidence or tests of a package older than the published one. `Hardware-tested` does not imply a complete playthrough or guaranteed frame rate; each port page describes the actual scope of testing.

No hardware test was run for this catalog. Initial catalog review: 2026-12-01; Doom DS Plus, UZDoom, OoT RGDS and SM64 RGDS entries added on 2026-12-05. Capture links reviewed on 2026-12-05. Capture links are listed only when a publicly accessible still image is available and documented as showing the actual RG DS or RG DS Plus dual-screen Linux port. Videos, generic game images and unverified media are not listed as captures. Entries without a qualifying image remain in the catalog.

## Not catalogued

[**GTA III**](ports/gta-iii.md) — ARM64, SDL2 and dual-screen build scripts exist, but there is no published release and no gameplay report as of 2026-12-01.

## 3DS recompilations (Pocket Native)

[Pocket Native](https://github.com/whovian64/pocket-native) recompiles a 3DS game ahead of time into a native program for the handheld's CPU, then runs it with the parts of a 3DS emulator the game still needs: system services, a GPU backend in OpenGL ES and audio. It is a fork of [Zakuro](https://github.com/fearkov/zakuro) and [3dsrecomp](https://github.com/fearkov/3dsrecomp), not an emulator that translates code while playing. No binaries or game data ship: you build from your own dump and keys.

These are compatibility reports, not ports written for the RG DS. They document boot and speed; none documents touch or per-game dual-screen behaviour, which the framework handles. Under BananaOS both panels light up from 0.6.0 on, but that is also framework-level — no per-game BananaOS test exists yet. Android-only reports are out of scope.

| Game | Device | Build | Upstream status | Tested scope |
| --- | --- | --- | --- | --- |
| [Pokémon Omega Ruby / Alpha Sapphire][pn-compat] | RG DS | ROCKNIX, 0.4.9 | Plays well | Alpha Sapphire averaged 98% speed; 0.4.7 stuttered less and ran cooler than 0.4.6 |
| [Fantasy Life][pn-compat] | RG DS | ROCKNIX, 0.5.0 | Plays well | Full speed through a 48-minute log, dipping only while first-run shaders build |
| [Final Fantasy Explorers][pn-compat] | RG DS | ROCKNIX, 0.5.0 | Plays well | Full speed through a 6-minute log once the first shaders build |
| [Tomodachi Life][pn-compat] | RG DS | ROCKNIX, 0.5.0 | Plays well | Full speed through a 6-minute log |

Upstream status is the project's playability rating, not a dual-screen verdict. Evidence pinned to [upstream `6faa8169`][pn-compat], reviewed 2026-11-29.

[pn-compat]: https://github.com/whovian64/pocket-native/blob/6faa816914e1a2c96b54b56788f65d51afae578a/docs/compatibility.md

## Excluded

[`docs/excluded.md`](docs/excluded.md) — every project checked and left out, with the evidence behind each decision.

## Contributing

Pull requests are welcome. Evidence rules and entry template: [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

Catalog text: [CC BY-SA 4.0](LICENSE.md). Games, ROMs, assets and binaries belong to their respective owners and are not redistributed here.
