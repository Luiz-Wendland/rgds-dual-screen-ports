# Contributing

This repository is a factual catalog of game ports with device-specific dual-screen support. Pull requests are welcome. Please follow the rules below.

## Commit messages

All commits must follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/). Use `type(scope): description`, with a short imperative description in English. Choose the type that reflects the actual change; scopes are optional under the specification but encouraged here.

Examples:

- `feat(catalog): add a native dual-screen port`
- `fix(links): correct a release URL`
- `docs(ports): clarify device compatibility`
- `chore(repo): update repository metadata`

Apply the same convention to squash-merge commit messages and avoid rewriting published history merely to normalize older messages.

## Inclusion checklist

- [ ] An **existing game**, not a homebrew originally created for the device.
- [ ] Runs on **Linux** as a Linux program. An adaptation that launches an Android game binary through a compatibility layer does not qualify.
- [ ] Has **real dual-screen support** — distinct content on each display, not simple mirroring and not just the lower display turned off.
- [ ] Support for the **RG DS or RG DS Plus is explicitly declared by the developer**.

If a criterion cannot be proven, do not add a catalog row. A project with neither a published build nor a demonstration of running on the device does not qualify, even when its code targets the hardware. Put it in `docs/excluded.md` with the reason, or in the README's **Not catalogued** section. Label QEMU-only evidence as not tested on hardware.

## Pocket Native rows

Games recompiled with [Pocket Native](https://github.com/whovian64/pocket-native) go in the dedicated README section, not in the catalog or `ports/`. Require an explicit RG DS or RG DS Plus report on Linux (ROCKNIX or BananaOS) in the upstream compatibility list, with firmware, Pocket Native version and a link pinned to that revision. Android-only reports do not qualify. Keep the upstream playability rating separate from what the report actually covers: a speed log does not prove touch or per-game dual-screen behaviour.

## Required evidence

These are mandatory for every entry:

1. **A direct link to the evidence** — the README section, release notes, commit or demonstration where the developer declares dual-screen support. A link to the repository root alone is not enough.
2. **Exact device model**, plus firmware only when the developer names it. Record Wayland, ARM64, Box64 and PortMaster as stack details, not as firmware. Say whether the named firmware was tested or only required.
3. **Last-reviewed date** in `YYYY-MM-DD` format.
4. **Verification level**, one of:
   - `Declared` — documented by the developer, no linked hardware test.
   - `Hardware-tested (developer)` — the developer reports testing on the device.
   - `Hardware-tested (community)` — independent confirmation by a third party.
   Add a qualifier when the evidence is narrower than the level implies (`partial` for interface-only or short-session checks, `earlier build` when the tested package predates the published one).
5. **Required original data** — every file or disc the user must supply, as the developer specifies it. Never write "not specified" when the project's README lists it.

Do not upgrade a verification level without linking the evidence that supports it. Do not record firmware compatibility for another system without a real test.

## Optional capture links

Include only publicly accessible still images (photos or screenshots) documented as showing the actual RG DS or RG DS Plus dual-screen Linux port. Do not use videos, generic game screenshots, mockups, indirect references or unverified media as captures. If no qualifying image is available, omit the Capture line; this does not change the entry's verification level or eligibility.

## Entry template

Create `ports/<slug>.md` and add one row to the matching device table in `README.md`.

```markdown
# Game name (year)

**Device:** RG DS | RG DS Plus
**Status:** Released | Pre-release | Beta | Experimental | Source only
**Verification:** Declared | Hardware-tested (developer) | Hardware-tested (community)
**Last reviewed:** YYYY-MM-DD

- Evidence: [link to the exact declaration, release, commit or demo]
- Repository: [link]
- Capture: [direct still-image link, optionally a gallery; omit this line if no qualifying image exists]

| Field | Value |
| --- | --- |
| Base | engine or port used |
| Firmware | exact firmware and version, marked tested or required, or `Not specified` |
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

## License of contributions

By contributing, you agree that your text is distributed under [CC BY-SA 4.0](LICENSE.md).
