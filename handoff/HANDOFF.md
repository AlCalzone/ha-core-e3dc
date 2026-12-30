# Handoff: E3/DC in Home Assistant core

Updated on 2026-12-30. The goal is the full integration in Home Assistant core, one feature per pull request. Nothing goes out as a HACS integration.

## Where things stand

Core declares the Platinum tier, with `e3dc-ess-modbus==0.4.0`. Merged in core:

- home-assistant/core#189806: config flow with zeroconf discovery, and the sensors.
- home-assistant/core#190858: EMS status binary sensors.
- home-assistant/core#190872: reconfigure flow.
- home-assistant/core#190876: diagnostics.
- home-assistant/core#190878: the sensors newer firmware serves.
- home-assistant/core#190888: bump `e3dc-ess-modbus` to 0.2.0.
- home-assistant/core#190972: Silver tier.
- home-assistant/core#191296: power meter and inverter devices.
- home-assistant/core#196639: bump to 0.3.0, with an inverter rescan every 10 minutes.
- home-assistant/core#196755: wallbox devices, polled every 5 seconds.
- home-assistant/core#196742: manual removal of stale devices.
- home-assistant/core#196750: icons.
- home-assistant/core#196756: `docs-known-limitations`.
- home-assistant/core#198240: `docs-examples`.
- home-assistant/core#198377: `repair-issues` exempt.
- home-assistant/core#198538: declared tier raised from Silver to Platinum, merged on 2026-12-16.
- home-assistant/core#199604: bump to 0.4.0, which has the `WallboxControl` flags.
- home-assistant/core#199601: wallbox switches, merged on 2026-12-29.

Merged in the docs: home-assistant/home-assistant.io#50091, #50272, #50274, #50275, #50276, #50340, #51601, #51627, #51650, #51652, #51653, #51926 and #52207. The brands move is merged as home-assistant/brands#11393.

Open:

- home-assistant/home-assistant.io#52380: wallbox energy in the Energy dashboard and the corrected limitation, a draft against `next`.

home-assistant/core#198554 was closed, because home-assistant/core#198559 by TimoPtr did the same and was merged on 2026-12-16.

New features are written in the core fork first. This repository keeps the notes in `TODO.md` and doesn't follow the code anymore. The drafts in `handoff/pr-bodies/` are the bodies of the first follow-up pull requests. They show the template and the tone for the next ones.

## Next

1. Get the wallbox switch pull requests merged. They're drafts until the user marks them ready.
2. Correct the "only reads" sentence in the docs once `current` is merged into `next`. Expect conflicts in `switch.py` between the wallbox switches and the remote control branch.
3. Remote control: setpoint holds, numbers and switches. The work is on `e3dc-remote-control` on `AlCalzone/homeassistant-core` and `e3dc-remote-control-docs` on `AlCalzone/home-assistant.io`, both from 2026-11-08. It's parked until the writes are tested on the real power station. Both branches predate home-assistant/core#191296, so expect conflicts when merging `dev`.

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
