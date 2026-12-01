# Excluded projects

Projects that came up during research and why they are not in the catalog. Each claim links to the developer's own repository or notes.

## Ports that switch the lower panel off

RG DS Plus game adaptations by [PolluxPT](https://github.com/PolluxPT) that run single-screen on purpose:

| Project | Documented lower panel |
| --- | --- |
| [Sonic Mania](https://github.com/PolluxPT/SonicMania-RGDSPlus) | Backlight off during play, restored on exit |
| [Shovel Knight](https://github.com/PolluxPT/ShovelKnight-RGDSPlus) | Lower screen powered off during play (Box64 build) |
| [Timespinner](https://github.com/PolluxPT/Timespinner-RGDSPlus) | Gameplay on the top screen only; lower backlight dimmed |
| [Bastion](https://github.com/PolluxPT/Bastion-RGDSPlus) | Lower screen disabled by default (`disable-lower-screen.txt`) |
| [SteamWorld Dig](https://github.com/PolluxPT/SteamWorldDig-RGDSPlus) | Lower screen switched off during play |
| [SteamWorld Dig 2](https://github.com/PolluxPT/SteamWorldDig2-RGDSPlus) | Lower screen switched off during play |
| [Braid](https://github.com/PolluxPT/Braid-RGDSPlus) | Lower backlight off during play (Box32) |
| [Shakedown Hawaii](https://github.com/PolluxPT/ShakedownHawaii-RGDSPlus) | Lower backlight disabled during gameplay |
| [Chasm](https://github.com/PolluxPT/Chasm-RGDSPlus) | Lower backlight off during play |
| [CLARC](https://github.com/PolluxPT/CLARC-RGDSPlus) | Bottom screen powered off during play (Box32) |
| [World of Goo](https://github.com/PolluxPT/WorldOfGoo-RGDSPlus) | Bottom backlight off during play (Box64) |
| [SteamWorld Heist](https://github.com/PolluxPT/SteamWorldHeist-RGDSPlus) | Lower screen switched off during play |
| [Mercenary Kings](https://github.com/PolluxPT/MercenaryKings-RGDSPlus) | `DISABLE_LOWER_SCREEN=1` in `port/APPS/MercenaryKings_RGDSPlus/settings.conf`; the launcher turns the backlight off |

This does not mean the ports are bad or fail on the device — only that they do not use the second screen.

## Screen modes that fail the content rule

- [ScummVM](https://github.com/PolluxPT/ScummVM-RGDSPlus) — the README offers two modes: lower screen only, or the same picture mirrored on both panels. Neither puts distinct content on the second screen. The engine-versus-single-game question is secondary: it fails the dual-screen criterion on its own.
- [Mario Kart Wii](https://github.com/PolluxPT/MarioKartWii-RGDSPlus) — output on the upper screen at 1024×768 with the lower backlight off. The original [MKW-3DS](https://github.com/MiniBandit/MKW-3DS) remake distributes maps and menus across two screens, but that behaviour is not preserved here.

## Minecraft Bedrock

[DankMiimer/minecraft-bedrock-handheld-port](https://github.com/DankMiimer/minecraft-bedrock-handheld-port) runs the Android build of Minecraft Bedrock on ARM Linux through the open-source [minecraft-linux](https://github.com/minecraft-linux/mcpelauncher-manifest) launcher. Its RGDS edition is an experimental second-screen companion (minimap, HUD, chat, items, settings), tested on one RG DS, and the author states it is no longer in active development.

The reason for exclusion is the Android binary and compatibility layer, not the operating system: it does run on Linux, and the dual-screen work is real. The catalog's Linux criterion is about the game running as a Linux program, which this is not.

## Other exclusions

- Generic **PortMaster** ports with no declared dual-screen adaptation.
- **Community original games** (homebrew created for the device).
- **Merely promising projects** — no release, no declared device support, or no evidence of using both screens.

## Re-evaluating an excluded project

If evidence of a dual-screen adaptation appears — code, a capture on real hardware, or a statement from the author — move the entry into `ports/`, add it to the README table, and record the new source of confirmation. A native Linux build with distinct content on both panels would also change the Minecraft Bedrock decision.
