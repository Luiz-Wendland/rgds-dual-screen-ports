# Excluded projects

Projects that came up during research and why they are not in the catalog. Each claim links to the developer's own repository.

## Ports that switch the lower panel off

Native RG DS Plus ports by [PolluxPT](https://github.com/PolluxPT) that run single-screen on purpose:

| Project | Documented lower panel |
| --- | --- |
| [Sonic Mania](https://github.com/PolluxPT/SonicMania-RGDSPlus) | Backlight off during play, restored on exit |
| [Shovel Knight](https://github.com/PolluxPT/ShovelKnight-RGDSPlus) | Lower screen powered off during play |
| [Timespinner](https://github.com/PolluxPT/Timespinner-RGDSPlus) | Lower backlight dimmed for 1024×768 fullscreen on the top panel |
| [Bastion](https://github.com/PolluxPT/Bastion-RGDSPlus) | Lower screen disabled by default (`disable-lower-screen.txt`) |
| [SteamWorld Dig](https://github.com/PolluxPT/SteamWorldDig-RGDSPlus) | Lower screen switched off during play |
| [SteamWorld Dig 2](https://github.com/PolluxPT/SteamWorldDig2-RGDSPlus) | Lower screen switched off during play |
| [Braid](https://github.com/PolluxPT/Braid-RGDSPlus) | Lower backlight off during play |
| [Shakedown Hawaii](https://github.com/PolluxPT/ShakedownHawaii-RGDSPlus) | Lower backlight disabled during gameplay |
| [Chasm](https://github.com/PolluxPT/Chasm-RGDSPlus) | Lower backlight off during play |
| [CLARC](https://github.com/PolluxPT/CLARC-RGDSPlus) | Bottom screen powered off during play |
| [World of Goo](https://github.com/PolluxPT/WorldOfGoo-RGDSPlus) | Bottom backlight off during play |
| [SteamWorld Heist](https://github.com/PolluxPT/SteamWorldHeist-RGDSPlus) | Lower screen switched off during play |

This does not mean the ports are bad or fail on the device — only that they do not use the second screen.

## Minecraft Bedrock

Android-derived runtime and an experimental companion whose development stopped. Fails the Linux-without-Android criterion. No repository link is recorded here because no maintained upstream was found at review time.

## Other exclusions

- Generic **PortMaster** ports with no declared dual-screen adaptation.
- **Community original games** (homebrew created for the device).
- **Merely promising projects** — no release, no declared device support, or no evidence of using both screens.
- [Mercenary Kings](https://github.com/PolluxPT/MercenaryKings-RGDSPlus) — no dual-screen documentation in the repository.

## Not evaluated

[ScummVM](https://github.com/PolluxPT/ScummVM-RGDSPlus) documents dual-screen modes, but it is an engine/emulator front end rather than a single game. The [Mario Kart Wii](https://github.com/PolluxPT/MarioKartWii-RGDSPlus) project is a remake adaptation and has not been checked against the inclusion rule.

## Re-evaluating an excluded project

If evidence of a dual-screen adaptation appears — code, a capture on real hardware, or a statement from the author — move the entry into `ports/`, add it to the README table, and record the new source of confirmation.
