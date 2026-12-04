# Handoff: E3/DC in Home Assistant core

Updated on 2026-12-04. The goal is the full integration in Home Assistant core, one feature per pull request. Nothing goes out as a HACS integration.

## Where things stand

Merged in core, at the Silver tier with `e3dc-ess-modbus==0.2.0`:

- home-assistant/core#189806: config flow with zeroconf discovery, and the sensors.
- home-assistant/core#190858: EMS status binary sensors.
- home-assistant/core#190872: reconfigure flow.
- home-assistant/core#190876: diagnostics.
- home-assistant/core#190878: the sensors newer firmware serves.
- home-assistant/core#190888: bump `e3dc-ess-modbus` to 0.2.0.
- home-assistant/core#190972: Silver tier.
- home-assistant/core#191296: power meter and inverter devices, merged on 2026-11-27.

Merged in the docs: home-assistant/home-assistant.io#50091, #50272, #50274, #50275, #50276 and #50340. The brands move is merged as home-assistant/brands#11393.

In the library, AlCalzone/e3dc-ess-modbus#1 is merged and released as 0.3.0. `inverters` now holds slot 0 and the slots that report a grid voltage. `async_find_inverters()` looks at the other slots again.

Open:

- home-assistant/core#196639, ready for review. It bumps `e3dc-ess-modbus` to 0.3.0, and the coordinator calls `async_find_inverters()` every 10 minutes. The rescan is part of the bump, because 0.3.0 alone would stop finding inverters connected after setup. Tested in a throwaway Home Assistant against the E3/DC One.
- home-assistant/home-assistant.io#51627, a draft against `next`: the docs for that rescan.
- home-assistant/home-assistant.io#51601, ready for review against `current`: the Energy dashboard example.
- Stale device removal: home-assistant/core#196742, a draft. Users delete a power meter or additional inverter device by hand once the power station no longer reports it. Automatic removal would delete a sleeping inverter every night, because it reports no grid voltage, the same as a removed one. A deleted part comes back on the next poll if the power station reports it again. Not tested on hardware, because the E3/DC One has no extra meter or inverter that could go missing. Docs: home-assistant/home-assistant.io#51650, a draft against `next`. It sets `stale-devices` to `done`.

New features are written in the core fork first. This repository keeps the notes in `TODO.md` and doesn't follow the code anymore. The drafts in `handoff/pr-bodies/` are the bodies of the first follow-up pull requests. They show the template and the tone for the next ones.

## Next

1. Remote control: setpoint holds, numbers and switches. The work is on `e3dc-remote-control` on `AlCalzone/homeassistant-core` (one commit) and `e3dc-remote-control-docs` on `AlCalzone/home-assistant.io`, both from 2026-11-08. It's parked until the writes are tested on the real power station. Before that test, merge `dev` into the core branch. home-assistant/core#191296 rewrote `coordinator.py`, `sensor.py` and `entity.py` after the branch was cut, so expect conflicts there.
2. Wallbox switches for solar mode, charging allowed and one-phase charging. The wallbox devices with binary sensors are in home-assistant/core#196755, a draft, with docs in home-assistant/home-assistant.io#51652. That PR also handles a wallbox configured after setup, the last case for `dynamic-devices`.
3. Gold tier. Besides `dynamic-devices`, which home-assistant/core#196755 covers, `docs-examples` is still `todo`. home-assistant/core#196750 covers `icon-translations`. home-assistant/core#196756 covers `docs-known-limitations`, with the docs in home-assistant/home-assistant.io#51653. home-assistant/core#196759 covers `repair-issues`. home-assistant/home-assistant.io#51601 covers `docs-examples`.

## Rules for this work

- A human reviews every change before it's submitted. Don't open pull requests or post comments without that review.
- Never remove anything from the PR templates, including unchecked boxes.
- No attribution lines in commits or PR descriptions.
- No forced line breaks in GitHub prose.
- Once a pull request is open, don't amend, squash or rebase its pushed commits. Merge `dev` or `next` instead.
- Tests check behavior that catches regressions. They don't pin down a scope that the next feature is meant to extend.
- Run `script/setup` in a fresh core worktree before committing. Run `uv run --no-sync python -m script.translations develop --integration e3dc` after changing `strings.json`. Plain `python3` lacks `orjson`.
- A library release needs the `publish` job approved by hand in the `pypi` environment.

## Other branches

The fork branches of the merged pull requests are still on both forks. `e3dc-integration` on the core fork is the October working branch from before this repository existed. It's kept as a backup.
