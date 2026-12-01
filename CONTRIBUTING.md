# Contributing

This repository is a factual catalog of game ports with device-specific dual-screen support. Pull requests are welcome. Please follow the rules below.

## Inclusion checklist

- [ ] An **existing game**, not a homebrew originally created for the device.
- [ ] Runs on **Linux**, without depending on an Android runtime.
- [ ] Has **real dual-screen support** — not simple mirroring and not just the lower display turned off.
- [ ] Support for the **RG DS or RG DS Plus is explicitly declared by the developer**.

If a criterion cannot be proven, do not add a catalog row. A project with neither a published build nor a demonstration of running on the device does not qualify, even when its code targets the hardware — put it in `docs/excluded.md` with the reason, or in the README's **Not catalogued** section. Label QEMU-only evidence as not tested on hardware.

## Pocket Native rows

Games recompiled with [Pocket Native](https://github.com/whovian64/pocket-native) go in the dedicated README section, not in the catalog or `ports/`. Require an explicit RG DS or RG DS Plus report on Linux (ROCKNIX or BananaOS) in the upstream compatibility list, with firmware, Pocket Native version and a link pinned to that revision. Android-only reports do not qualify. Keep the upstream playability rating (`Upstream status`) separate from what the report actually covers: a speed log does not prove touch or per-game dual-screen behaviour.

## Required evidence

These are mandatory for every entry:

1. **A direct link to the evidence** — the README section, release notes, commit or demonstration where the developer declares dual-screen support. A link to the repository root alone is not enough.
2. **Exact device model**, plus firmware only when the developer names it. Record Wayland, ARM64 and PortMaster as stack details, not as firmware.
3. **Last-reviewed date** in `YYYY-MM-DD` format.
4. **Verification level**, one of:
   - `Declared` — documented by the developer, no linked hardware test.
   - `Hardware-tested (developer)` — the developer reports testing on the device.
   - `Hardware-tested (community)` — independent confirmation by a third party.
   Add a qualifier only when the evidence is narrower than the level implies (`hardware-tested (partial)` for interface-only checks).
5. **Required original data** — every file or disc the user must supply, as the developer specifies it. Never write "not specified" when the project's README lists it.

Do not upgrade a verification level without linking the evidence that supports it. Do not record firmware compatibility for another system without a real test.

## Entry template

Create `ports/<slug>.md` and add one row to the matching device table in `README.md`.

```markdown
# Game name (year)

**Device:** RG DS | RG DS Plus
**Category:** Dedicated UI | Interactive UI | Extended View | Hybrid
**Status:** Released | Pre-release | Beta | Experimental | Source only
**Verification:** Declared | Hardware-tested (developer) | Hardware-tested (community)
**Last reviewed:** YYYY-MM-DD

- Evidence: [link to the exact declaration, release, commit or demo]
- Repository: [link]
- Capture: [link, or "none published separately"]

| Field | Value |
| --- | --- |
| Base | engine or port used |
| Firmware tested | exact firmware and version, or `Not specified` |
| Stack | runtime details (Wayland, ARM64, PortMaster), not firmware |
| Version | version and documented date |
| Top screen | what is displayed |
| Bottom screen | what is displayed |
| Touchscreen | how it is used, or `Not documented` |
| Required original data | files the user must supply |

## Notes

Behavior and what the author actually declared.

## Limitations

Known faults, untested areas and firmware caveats.
```

## Writing rules

- Use descriptive, verifiable language. Keep `declared`, `hardware-tested` and `not tested` distinct.
- Do not turn estimates into measurements. Do not claim performance without a source.
- No praise or ranking: describe what the project does, not how impressive it is.
- Do not repeat the catalog row inside the page. The page carries evidence, requirements and limitations.
- Remove tracking parameters (`?utm_source=...`) from URLs.
- Preserve valid information when correcting an entry instead of replacing the whole file.
- No links to ROMs, proprietary data or binaries hosted outside the authors' official projects.
- No speculation about future ports, difficulty or compatibility with other firmware.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for every commit, for example:

- `docs: add Balatro dual-screen entry`
- `docs: update evidence link for Silent Hill`
- `fix: correct firmware label for AM2R`
- `chore: add awesome-list topic`

## License of contributions

By contributing, you agree that your text is distributed under [CC BY-SA 4.0](LICENSE.md).
