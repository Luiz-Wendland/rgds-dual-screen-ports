# RG DS Dual-Screen Game Ports

Catalog of existing Linux games adapted to use both screens of the Anbernic RG DS and RG DS Plus. Each entry links to the developer's project; this repo hosts no ports, ROMs or binaries.

A game is listed only when it is an existing game (not homebrew made for the device), runs on Linux without an Android runtime, and the developer explicitly declares real dual-screen support for the RG DS or RG DS Plus. Simple mirroring and a disabled lower screen do not count. AM2R is included as a port of an existing game, with that caveat. A project with neither a published build nor a demonstration of running on the device stays out of the catalog, even if its code targets the hardware.

## Catalog

Eight entries, grouped by device. Evidence links, install requirements and limitations are on each game's page.

### RG DS Plus

| Game | Firmware tested | Second screen | State | Download |
| --- | --- | --- | --- | --- |
| **[Silent Hill](ports/silent-hill.md)** | ROCKNIXDS 1.6.3-plus | Live inventory, map and options | Released · hardware-tested | [Release](https://github.com/aumVilohm/silent-hill-ds-plus/releases) |
| **[Red Alert](ports/red-alert.md)** | ROCKNIXDS 1.6.3-plus | Battlefield and construction | Released · declared | [Release](https://github.com/aumVilohm/red-alert-ds-plus/releases) |
| **[Balatro](ports/balatro.md)** | Not specified ¹ | Cards, shop, blinds, buttons | Pre-release · hardware-tested | [Release](https://github.com/LPF970915/Balatro-for-RGDSplus/releases) |
| **[Stardew Valley](ports/stardew-valley.md)** | Not specified ¹ | Inventory, crafting, map, quests, farm | Released · hardware-tested (partial) | [Release](https://github.com/LPF970915/Stardew-Valley-for-RGDSplus/releases) |
| **[Diablo II](ports/diablo-ii.md)** | Not specified ¹ | Continuous world across both panels | Released · hardware-tested | [Release](https://github.com/LPF970915/Diablo-II-for-RGDSplus/releases) |
| **[Slay the Spire](ports/slay-the-spire.md)** | Not specified ¹ | Hand and action area | Experimental · declared | [Build](https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus/releases) |
| **[The Legend of Zelda: A Link to the Past](ports/zelda3.md)** | BananaOS | Items, map, counters, hearts, settings | Released · hardware-tested | [Release](https://github.com/Luiz-Wendland/zelda3-rgds/releases) |

### RG DS (original)

| Game | Firmware tested | Second screen | State | Download |
| --- | --- | --- | --- | --- |
| **[AM2R](ports/am2r.md)** | Stock Linux 1.1-261008 | Interactive map and HUD (touch) | Beta · hardware-tested | [Beta](https://github.com/PatchDev-AM2ARM/AM2ARM/releases) |

¹ The developer documents the stack (Linux/Wayland on the dual 1024×768 panels) but not an exact firmware build.

- **State:** the first word is the author's release label — `Released`, `Pre-release`, `Beta`, `Experimental`. After the dot comes the evidence: `declared` = documented by the developer, no linked hardware report · `hardware-tested` = the developer reports testing on the device.
- **Second screen:** what the lower panel actually shows. Mirroring and a switched-off panel are excluded by the inclusion rule.
- **Firmware tested** is the build the developer names. Wayland, ARM64 and PortMaster are stack details and stay on each game's page.
- **Caveats:** Balatro's R4.5 is published as a GitHub pre-release. Stardew Valley passed interface captures on hardware, but a known out-of-memory fault is unfixed. Diablo II needs an external ARM core and bundled Wine/Weston runtimes, so it is not a self-contained native port.

No hardware test was run for this catalog; last reviewed 2026-12-01. No public dual-screen capture beyond Zelda3's was located during the review — Balatro, Stardew Valley and Diablo II describe capture-based checks in their release notes without linking images.

## Not catalogued

[**GTA III**](ports/gta-iii.md) — a source tree with RG DS Plus build and deploy scripts, but no published release and no gameplay report as of 2026-12-01. Kept as a record; it does not meet the evidence bar for the catalog.

## 3DS recompilations (Pocket Native)

[Pocket Native](https://github.com/whovian64/pocket-native) recompiles a 3DS game's code on your PC into a native handheld build. The 3DS top screen goes to the upper panel, the bottom screen to the lower one, both touchscreens work, and L2/FN+L1 swaps them. ROCKNIX and Android are covered. Under BananaOS both panels light up from Pocket Native 0.6.0, but that is a framework-level report — no per-game BananaOS test exists yet. Android-only reports are out of scope. No binaries or game data ship: you build from your own dump and keys.

These are compatibility reports for an emulation-free runtime, not ports written for the RG DS. The reports below document boot and speed; none of them documents touch or dual-screen behaviour for that specific game, which Pocket Native handles at framework level.

| Game | Device | Build | Upstream status | Tested scope |
| --- | --- | --- | --- | --- |
| [Pokémon Omega Ruby / Alpha Sapphire][pn-compat] | RG DS | ROCKNIX, 0.4.9 | Plays well | Alpha Sapphire averaged 98% speed; 0.4.7 stuttered less and ran cooler than 0.4.6 |
| [Fantasy Life][pn-compat] | RG DS | ROCKNIX, 0.5.0 | Plays well | Full speed through a 48-minute log, dipping only while first-run shaders build |
| [Final Fantasy Explorers][pn-compat] | RG DS | ROCKNIX, 0.5.0 | Plays well | Full speed through a 6-minute log once the first shaders build |
| [Tomodachi Life][pn-compat] | RG DS | ROCKNIX, 0.5.0 | Plays well | Full speed through a 6-minute log |

Upstream status is the project's playability rating, not a dual-screen verdict. Evidence pinned to [upstream `6faa8169`][pn-compat], reviewed 2026-11-29.

[pn-compat]: https://github.com/whovian64/pocket-native/blob/6faa816914e1a2c96b54b56788f65d51afae578a/docs/compatibility.md

## Excluded

[`docs/excluded.md`](docs/excluded.md) — projects checked and left out, with the evidence for each decision: ports that switch the lower panel off (Sonic Mania, Shovel Knight, Timespinner, Bastion, SteamWorld Dig 1 and 2, Braid, Shakedown Hawaii, Chasm, CLARC, World of Goo and SteamWorld Heist), Android-dependent Minecraft Bedrock, generic PortMaster ports and device homebrew.

## Contributing

Pull requests are welcome. Evidence rules, entry template and commit convention: [`CONTRIBUTING.md`](CONTRIBUTING.md). Every entry records a direct evidence link, exact device, firmware only when the developer names it, review date and verification level.

## License

Catalog text: [CC BY-SA 4.0](LICENSE.md). Games, ROMs, assets and binaries belong to their respective owners and are not redistributed here.
