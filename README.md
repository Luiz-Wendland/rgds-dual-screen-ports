# RG DS Dual-Screen Game Ports

Catalog of existing Linux games adapted to use both screens of the Anbernic RG DS and RG DS Plus. Each row links to the developer's project; this repo hosts no ports, ROMs or binaries.

A game is listed only when it is an existing game (not homebrew made for the device), runs on Linux without an Android runtime, and the developer explicitly declares real dual-screen support for the RG DS or RG DS Plus. Simple mirroring and a disabled lower screen do not count. AM2R is included as a port of an existing game, with that caveat.

## Catalog

| Game | Device | Firmware tested | Stack | Dual-screen use | Status | Verification | Download |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Silent Hill](ports/silent-hill.md) | RG DS Plus | ROCKNIXDS 1.6.3-plus | — | Dedicated UI — inventory, map | Released | Hardware-tested (developer) | [Release](https://github.com/aumVilohm/silent-hill-ds-plus/releases) |
| [Red Alert](ports/red-alert.md) | RG DS Plus | ROCKNIXDS 1.6.3-plus | — | Interactive UI — radar, army stats | Released | Declared | [Release](https://github.com/aumVilohm/red-alert-ds-plus/releases) |
| [Balatro](ports/balatro.md) | RG DS Plus | Not specified | Linux/Wayland | Interactive UI — cards, shop | Released | Hardware-tested (developer) | [Release](https://github.com/LPF970915/Balatro-for-RGDSplus/releases) |
| [Stardew Valley](ports/stardew-valley.md) | RG DS Plus | Not specified | Linux ARM64/Wayland | Hybrid — secondary UI / extended view | Released | Declared | [Release](https://github.com/LPF970915/Stardew-Valley-for-RGDSplus/releases) |
| [Diablo II](ports/diablo-ii.md) | RG DS Plus | Not specified | Linux/Wayland + PortMaster | Extended View — world spans both screens | Released | Declared | [Release](https://github.com/LPF970915/Diablo-II-for-RGDSplus/releases) |
| [Slay the Spire](ports/slay-the-spire.md) | RG DS Plus | Not specified | Linux/Wayland + PortMaster | Interactive UI — cards, actions | Experimental | Declared | [Experimental build](https://github.com/LPF970915/Slay-the-Spire-for-RGDSplus/releases) |
| [GTA III](ports/gta-iii.md) | RG DS Plus | Not specified | Linux ARM64 | Interactive UI — radar, HUD, camera | Source only | Declared | [Source](https://github.com/lualiliu/REGTA-RGDSPLUSPort-Complete) |
| [AM2R](ports/am2r.md) | RG DS | Stock Linux 1.1-261008 | — | Interactive UI — map, HUD | Beta | Declared | [Beta](https://github.com/PatchDev-AM2ARM/AM2ARM/releases) |
| [The Legend of Zelda: A Link to the Past](ports/zelda3.md) | RG DS Plus | Banana OS | — | Interactive UI — HUD, map, touch controls, 4:3 game view | Released | Hardware-tested (developer) | [Release](https://github.com/Luiz-Wendland/zelda3-rgds/releases) |

- **Firmware tested** = exact firmware declared by the developer; `Not specified` means the project documents only its stack. **Stack** = runtime details (Wayland, ARM64, PortMaster), not a firmware compatibility claim.
- **Status:** Released = packaged build · Beta · Experimental = author's label · Source only = no published binary.
- **Verification:** Declared = documented by the developer, no linked hardware report · Hardware-tested (developer) = developer reports testing on the device · Hardware-tested (community) = independent confirmation. No hardware test was run for this catalog; last reviewed 2026-11-29.
- **Use types:** Dedicated UI = interface on each screen · Interactive UI = controls on the second screen · Extended View = world spans both · Hybrid = switches between the two.

Details, evidence links and limitations are on each game's page. Only Zelda3 links dual-screen captures; no other developer-published capture was found at last review.

## 3DS recompilations (Pocket Native)

[Pocket Native](https://github.com/whovian64/pocket-native) recompiles a 3DS game's code on your PC into a native handheld build. The 3DS top screen goes to the RG DS top panel and the bottom screen to the bottom panel, both touchscreens work, and L2/FN+L1 swaps them. ROCKNIX and Android are covered. Under BananaOS both panels light up from Pocket Native 0.6.0 on the RG DS and RG DS Plus, but that is a framework-level report: none of the builds below has a per-game BananaOS test yet. Android-only reports are out of scope. No binaries or game data ship — you build from your own dump and keys. **Upstream status** is the project's playability rating; **Verification** is the evidence for dual-screen operation on the device. Evidence below is pinned to [upstream `6faa8169`][pn-compat], reviewed 2026-11-29.

| Game | Device | Build | Upstream status | BananaOS | Context | Verification |
| --- | --- | --- | --- | --- | --- | --- |
| [Pokémon Omega Ruby and Alpha Sapphire][pn-compat] | RG DS | ROCKNIX, PN 0.4.9 | Plays well | Not tested | Alpha Sapphire averaged 98% speed. Version 0.4.7 stuttered less and ran cooler than 0.4.6; per-game options cover outlines, battle shading and the battle menu. | Hardware-tested (community) |
| [Fantasy Life][pn-compat] | RG DS | ROCKNIX, PN 0.5.0 | Plays well | Not tested | Full speed through a 48-minute log, dipping only while first-run shaders build. | Hardware-tested (community) |
| [Final Fantasy Explorers][pn-compat] | RG DS | ROCKNIX, PN 0.5.0 | Plays well | Not tested | Full speed through a 6-minute log once the first shaders build. | Hardware-tested (community) |
| [Tomodachi Life][pn-compat] | RG DS | ROCKNIX, PN 0.5.0 | Plays well | Not tested | Full speed through a 6-minute log. | Hardware-tested (community) |

[pn-compat]: https://github.com/whovian64/pocket-native/blob/6faa816914e1a2c96b54b56788f65d51afae578a/docs/compatibility.md

## Work in progress

None. A row needs a linked demonstration of dual-screen operation on real hardware or in QEMU. QEMU-only results must be labeled as not tested on the device; technical potential alone is not enough.

## Excluded

[`docs/excluded.md`](docs/excluded.md) — ports without confirmed dual-screen support (Sonic Mania, Shovel Knight, Timespinner, Bastion, SteamWorld Dig 1 and 2, Braid, Mercenary Kings, Shakedown Hawaii), Android-dependent Minecraft Bedrock, generic PortMaster ports and device homebrew.

## Contributing

Pull requests are welcome. Evidence rules, entry template and commit convention: [`CONTRIBUTING.md`](CONTRIBUTING.md). Every entry records a direct evidence link, exact device and firmware, review date and verification level.

## License

Catalog text: [CC BY-SA 4.0](LICENSE.md). Games, ROMs, assets and binaries belong to their respective owners and are not redistributed here.
