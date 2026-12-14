# Handoff: E3/DC in Home Assistant core

Updated on 2026-12-14. The goal is the full integration in Home Assistant core, one feature per pull request. Nothing goes out as a HACS integration.

## Where things stand

Core declares the Silver tier, with `e3dc-ess-modbus==0.3.0`. Merged in core:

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

Merged in the docs: home-assistant/home-assistant.io#50091, #50272, #50274, #50275, #50276, #50340, #51601, #51627, #51650, #51652, #51653 and #51926. The brands move is merged as home-assistant/brands#11393.

Open:

- home-assistant/core#196759, a draft: repair issues for `not_e3dc` and `serial_mismatch`, and `repair-issues` set to `done`. `dev` is merged in as 14ac82d7d53, so the conflict silamon asked about is gone. Their change request is still open. One Copilot thread about the description waits for a reply. The description itself is fixed.
- home-assistant/core#198240, ready for review: sets `docs-examples` to `done`, from `e3dc-docs-examples`. The rule needs automation examples. home-assistant/home-assistant.io#51926 adds two and is merged.

New features are written in the core fork first. This repository keeps the notes in `TODO.md` and doesn't follow the code anymore. The drafts in `handoff/pr-bodies/` are the bodies of the first follow-up pull requests. They show the template and the tone for the next ones.

## Next

1. Get home-assistant/core#196759 merged. It waits on silamon. Don't re-request reviews.
2. Get home-assistant/core#198240 merged. With home-assistant/home-assistant.io#51926, merged, it adds the automation examples and set `docs-examples` to `done`, the last Gold rule after `repair-issues`.
3. Raise the declared tier to Gold, without changing any rule status.
4. Wallbox switches for solar mode, charging allowed and one-phase charging. The library bits 1, 2 and 12 are writable. Expect conflicts in `switch.py` with the remote control branch.
5. Remote control: setpoint holds, numbers and switches. The work is on `e3dc-remote-control` on `AlCalzone/homeassistant-core` and `e3dc-remote-control-docs` on `AlCalzone/home-assistant.io`, both from 2026-11-08. It's parked until the writes are tested on the real power station. Both branches predate home-assistant/core#191296, so expect conflicts when merging `dev`.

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
