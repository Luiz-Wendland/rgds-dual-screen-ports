# Excluded projects

Projects that appeared during research and why they are not in the catalog. This avoids repeating the same investigation.

## Dual-screen support not confirmed

Ports for the RG DS Plus were found for:

- Sonic Mania
- Shovel Knight
- Timespinner
- Bastion
- SteamWorld Dig
- SteamWorld Dig 2
- Braid
- Mercenary Kings
- Shakedown Hawaii

Most are by [PolluxPT](https://github.com/PolluxPT).

**Reason for exclusion:** no confirmation of an adaptation to both screens was found. In particular, **Sonic Mania and Shovel Knight explicitly turn off the lower display** during play, which fails the dual-screen criterion.

This does not mean these are bad ports or that they fail on the device — only that they do not pass this catalog's filter.

## Minecraft Bedrock

**Reason for exclusion:** it uses a runtime based on the Android version and an experimental companion whose development was stopped. It fails the Linux-without-Android criterion.

## Other exclusions

- Generic **PortMaster** ports without declared dual-screen adaptation.
- **Community original games** (homebrews created for the device).
- **Merely promising projects** — no release, no declared device support, or no evidence of using both screens.

## Re-evaluating an excluded project

If evidence of a dual-screen adaptation appears — code, a capture on real hardware, or a statement from the author — move the entry into `ports/`, update both README tables, and record the new source of confirmation.
