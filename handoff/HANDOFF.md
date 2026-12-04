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

No E3/DC pull requests or issues are open. `e3dc-ess-modbus` 0.2.0 is the latest library release.

New features are written in the core fork first. This repository keeps the notes in `TODO.md` and doesn't follow the code anymore. The drafts in `handoff/pr-bodies/` are the bodies of the first follow-up pull requests. They show the template and the tone for the next ones.

## Next: remote control

Setpoint holds, numbers and switches. The work is on these fork branches, both from 2026-11-08:

- `e3dc-remote-control` on `AlCalzone/homeassistant-core`, one commit.
- `e3dc-remote-control-docs` on `AlCalzone/home-assistant.io`.

It's parked until the writes are tested on the real power station. Before that test, merge `dev` into the core branch. home-assistant/core#191296 rewrote `coordinator.py`, `sensor.py` and `entity.py` after the branch was cut, so expect conflicts there.

## After that

These go one after another:

1. Wallbox devices with sensors and switches. They come after remote control because both add to `switch.py`.
2. Stale device removal.
3. Dynamic devices. Two cases still need a reload:
   - An inverter slot that refuses or times out during setup. This needs a way in `e3dc-ess-modbus` to look at the missing slots again, a release, and a bump pull request in core.
   - A wallbox configured after setup. The wallbox pull request handles it.
4. Gold tier. Besides `dynamic-devices` and `stale-devices`, `docs-examples`, `docs-known-limitations`, `icon-translations` and `repair-issues` are still `todo`.

Two smaller cleanups from the review of home-assistant/core#191296 are also open. `TODO.md` has the details:

- `_grid_meter` in `sensor.py` doesn't check `is_installed`, but `_installed_meters` in `coordinator.py` does.
- Polling all 8 inverter slots costs 3 Modbus requests per poll, against 1 for slot 0 alone.

## Rules for this work

- A human reviews every change before it's submitted. Don't open pull requests or post comments without that review.
- Never remove anything from the PR templates, including unchecked boxes.
- No attribution lines in commits or PR descriptions.
- No forced line breaks in GitHub prose.
- Once a pull request is open, don't amend, squash or rebase its pushed commits. Merge `dev` or `next` instead.
- Tests check behavior that catches regressions. They don't pin down a scope that the next feature is meant to extend.
- Run `script/setup` in a fresh core worktree before committing. Run `uv run --no-sync python -m script.translations develop --integration e3dc` after changing `strings.json`. Plain `python3` lacks `orjson`.

## Other branches

The fork branches of the merged pull requests are still on both forks. `e3dc-integration` on the core fork is the October working branch from before this repository existed. It's kept as a backup.
