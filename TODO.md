# Getting `e3dc` into Home Assistant core

This repository holds the full integration. Core takes it in small pull requests: the first one has the config flow and one platform at the Bronze tier, and every later one adds one feature. The steps below follow [Creating your first integration](https://contributors.home-assistant.io/core/integrations/create/) and [Submitting a pull request](https://contributors.home-assistant.io/core/development/submitting/#new-integrations).

## 1. Before anything is submitted

- [x] Fix the tests against core `dev`. Core now rejects a boolean from `async_setup_entry` and `async_unload_entry` (home-assistant/core#187778), and its snapshots now show `device_id` and `config_subentry_id`.
- [x] Add `timeout-minutes: 20` to the CI job. The run for `8988414` hung until GitHub cancelled it after 6 hours.
- [x] Commit both.
- [x] Remove the CI workflow, which failed since 2026-11-06. It tested the copy of the integration in this repository, and core has replaced that copy. Removed on 2026-12-30.
- [x] Raise `homeassistant` in `hacs-e3dc/hacs.json` to `2026.11.0b0`. That is the first release with `async_unload_platforms_or_raise` (home-assistant/core#185989) and with `None` accepted from `async_setup_entry` (home-assistant/core#187778). 2026.10 treats `None` as a failed setup.
- [x] Not needed any more, because home-assistant/core#189806 is merged: ask in the [#core channel](https://discord.com/channels/330944238910963714/1475552721515053268) whether `e3dc` belongs in core. The guide wants a custom integration with a user base first. `e3dc` goes straight to core, with no custom integration release.
- [x] Test against a real power station.
- [x] Remove the "not tested on real hardware" notes from the library README and from this repository's README.

## 2. Publish `e3dc-ess-modbus` 0.1.0

The [dependency-transparency](https://contributors.home-assistant.io/core/quality-scale/dependency-transparency/) rule wants an OSI license, a PyPI release built by public CI, and a git tag for every PyPI version. The repository has the Apache 2.0 license and `publish.yml` already. The `pypi` environment exists, with required reviewers and the `*.*.*` tag rule.

- [x] On PyPI, add a pending trusted publisher: project `e3dc-ess-modbus`, owner `AlCalzone`, repository `e3dc-ess-modbus`, workflow `publish.yml`, environment `pypi`.
- [x] Check that CI is green on `main`.
- [x] Draft a GitHub release with the tag `0.1.0` on `main`, and publish it.
- [x] Approve the `publish` job in the Actions tab.
- [x] Check that https://pypi.org/project/e3dc-ess-modbus/0.1.0/ exists.
- [x] Switch the CI here from the git install to `e3dc-ess-modbus==0.1.0`.
- [x] Set `dependency-transparency: done` in `quality_scale.yaml`.

## 3. Brand images

Brands live in [home-assistant/brands](https://github.com/home-assistant/brands), in `core_integrations/<domain>/`. The repository already has `custom_integrations/e3dc`, from home-assistant/brands#9209 for [e3dc-homeassistant](https://github.com/JohannLegler/e3dc-homeassistant). The brands README says a core domain takes precedence over a custom one, so this doesn't block the core domain.

- [x] Keep the domain `e3dc`. Sofar was submitted as `sofar_modbus`, and @joostlek asked in review "why sofar_modbus, and why not sofar?" (home-assistant/core#179329). It was renamed to `sofar`.
- [x] Open the brands pull request: home-assistant/brands#11393 moves the 8 existing images from `custom_integrations/e3dc` to `core_integrations/e3dc`.
- [x] Set `brands: done` in `quality_scale.yaml`, with the brands pull request linked from the core one.
- [x] Get home-assistant/brands#11393 merged.

## 4. First core pull request: config flow and sensors

Scope: Bronze tier, one platform, nothing extra. Core reviewers close large first pull requests.

Keep:

- [x] `manifest.json`, with `"quality_scale": "bronze"`.
- [x] `config_flow.py` with the user step only.
- [x] `__init__.py` with setup, the serial number check and unload. Only the sensor platform.
- [x] `coordinator.py` with the readings coordinator only.
- [x] `entity.py` with the base entity on the power station device only.
- [x] `sensor.py` with the `power` block only: PV, battery, house, grid, additional feeder and wallbox power, battery state of charge, autarky, self-consumption, and the emergency power status.
- [x] `strings.json` trimmed to the kept entities, errors and exceptions.
- [x] `quality_scale.yaml` with every Bronze rule `done` or `exempt`. Every higher rule goes back to `todo`, except the ones that are honestly `exempt`.
- [x] Tests: `test_config_flow.py`, `test_init.py`, `test_sensor.py` and the sensor snapshot. Full coverage of `config_flow.py`, the rest above 95 %.

Leave out, for later pull requests:

- `reconfigure` step, `diagnostics.py`, `icons.json` (unless a kept entity needs it).
- The settings coordinator, `holds.py`, `number.py`, `switch.py`, `binary_sensor.py`.
- Sensors from `battery_limits`, `grid_control`, `wide_power_meters` and `inverter_mode_control`.
- Power meter, inverter and wallbox devices, adding them on the fly, and removing stale ones.

Steps:

- [x] Branch from the latest core `dev`.
- [x] Copy the trimmed integration and tests into core.
- [x] Add the domain to `.strict-typing`.
- [x] Run `python3 -m script.hassfest` and `python3 -m script.gen_requirements_all`. They update `CODEOWNERS`, `homeassistant/generated/config_flows.py`, `homeassistant/generated/integrations.json`, `mypy.ini` and `requirements_all.txt`.
- [x] Run `python3 -m script.translations develop --integration e3dc`, then `uv run --no-sync pytest tests/components/e3dc`.
- [x] Run `uv run --no-sync prek run --all-files`.
- [x] Set the integration up in a running Home Assistant against the real power station.
- [x] Search the diff for `TODO`.
- [x] Open the pull request as a draft with the full template: home-assistant/core#189806, from `AlCalzone:add-e3dc-integration`. It links the library repository, the `publish.yml` workflow and the `0.1.0` tag.
- [x] Link the brands pull request in its description, and set `brands: done`.
- [x] Link the docs pull request in its description.
- [x] Mark the core, docs and brands pull requests ready for review.
- [x] Port the review fixes from home-assistant/core#189806 here: close the station after a failed probe in the config flow.
- [x] In e3dc-ess-modbus, make `async_detect()` close the station when setup fails.
- [x] Port the later review changes here: zeroconf discovery, sensors only for installed hardware, battery power positive while discharging, and aborting discovery when the probe fails.
- [x] Get home-assistant/core#189806 merged.
- [x] Release the `async_detect()` fix. It went out in e3dc-ess-modbus 0.2.0 instead of 0.1.1.
- [x] Sign the CLA if the bot asks.

## 5. Documentation pull request

- [x] Trim `docs/e3dc.markdown` to the first pull request: `ha_platforms: [sensor]`, no reconfiguration section, no binary sensor, number, switch or wallbox sections, and no examples that need them.
- [x] Target 2026.12 with `ha_release`. The 2026.12 beta starts at the end of November, so the core pull request has to be merged before then. Otherwise, bump the release.
- [x] Open it against the `next` branch of home-assistant.io and link it from the core pull request: home-assistant/home-assistant.io#50091, as a draft.
- [x] Get home-assistant/home-assistant.io#50091 merged.

## 6. Follow-up pull requests

One feature each. Each one updates `quality_scale.yaml`, the docs page and the tests. Since the station sensors, these are written in the core fork first. This repository only keeps the notes and doesn't follow the code anymore.

Merged in core and docs:

- [x] Binary sensors for the EMS status bits: home-assistant/core#190858. Docs: home-assistant/home-assistant.io#50272.
- [x] Reconfigure flow: home-assistant/core#190872. Docs: home-assistant/home-assistant.io#50274.
- [x] Diagnostics: home-assistant/core#190876. Docs: home-assistant/home-assistant.io#50275.
- [x] Bump e3dc-ess-modbus to 0.2.0: home-assistant/core#190888.
- [x] Remaining station sensors: battery limits, failsafe timeouts, inverter mode, SG Ready. home-assistant/core#190878. Docs: home-assistant/home-assistant.io#50276.
- [x] Raise the declared tier to Silver: home-assistant/core#190972.
- [x] Get the four docs pull requests merged.
- [x] Power meter and inverter devices with their sensors: home-assistant/core#191296 and home-assistant/home-assistant.io#50340, merged on 2026-11-27. Each device is named after its slot, e.g. **Inverter 1** and **Power meter 2**.
- [x] Move the part discovery from `sensor.py` into the coordinator. `_async_update_data` builds `coordinator.parts` once per poll. This landed with home-assistant/core#191296.

- [x] Bump `e3dc-ess-modbus` to 0.3.0, with the coordinator calling `async_find_inverters()` every 10 minutes: home-assistant/core#196639. Docs: home-assistant/home-assistant.io#51627. An inverter connected after setup, or a slot that refuses or times out during setup, now shows up without a reload.
- [x] Wallbox devices with the Charging (bit 3) and Type 2 plug (bit 5) binary sensors: home-assistant/core#196755. Docs: home-assistant/home-assistant.io#51652. The coordinator polls `wallboxes` every 5 seconds, which covers a wallbox configured after setup.
- [x] Manual removal of stale power meter, inverter and wallbox devices: home-assistant/core#196742. Automatic removal would delete a sleeping inverter every night, because it reports no grid voltage, the same as a removed one.
- [x] Icons for 20 entities, `icon-translations` done: home-assistant/core#196750.
- [x] `docs-known-limitations` done: home-assistant/core#196756. Docs: home-assistant/home-assistant.io#51653.
- [x] Energy dashboard example in the docs: home-assistant/home-assistant.io#51601. It doesn't cover `docs-examples` on its own, see below.
- [x] `dynamic-devices` done, with the rescan and the wallbox devices above.

Still to do:

- [x] `repair-issues` exempt: home-assistant/core#198377, merged on 2026-12-16. Both setup errors the user has to fix already raise `ConfigEntryError` with a translated message. home-assistant/core#196759 added repair issues for them, but joostlek said on 2026-12-14 that integrations just raise `ConfigEntryError`, and a reconfigure shortcut would belong in a central place. #196759 was closed on 2026-12-15. Its code stays on `e3dc-repair-issues` on the core fork.
- [x] Docs for deleting stale devices: home-assistant/home-assistant.io#51650, merged on 2026-12-14. It puts the steps under a **Deleting devices** heading and covers wallboxes.
- [x] `docs-examples` done: home-assistant/core#198240, merged on 2026-12-14. Docs: home-assistant/home-assistant.io#51926 adds two automation examples. The Energy dashboard example alone didn't meet the rule, because it asks for automations or blueprints.
- [x] Raise the declared tier to Platinum: home-assistant/core#198538, merged on 2026-12-16. It changed only `manifest.json`.
- [x] Dedicated `device_in_use` error in the config flow: home-assistant/core#198559 by TimoPtr, merged on 2026-12-16. Our home-assistant/core#198554 did the same and was closed.
- [ ] Remote control: setpoint holds, numbers and switches. Branches `e3dc-remote-control` on the core fork and `e3dc-remote-control-docs` on the docs fork, from 2026-11-08. No pull requests yet. The writes haven't been tested on the real power station yet.
  - `dev` was merged into the core branch on 2026-12-30 (81494a7f621). The 113 e3dc tests pass at 100 % coverage, and hassfest and mypy pass. The docs branch hasn't been updated yet.
  - Read on 2026-12-30, firmware H20_2026_44: the power station serves `battery_control` and `grid_control`. The last written feed-in limit reads 0 W, and both failsafe timeouts are 30 s.
  - Open: the signs don't match. The **Battery power** sensor is positive while discharging, but the **Battery power setpoint** number takes positive values for charging.
- [x] Wallbox switches for solar mode, charging allowed and one-phase charging: home-assistant/core#199601 and home-assistant/home-assistant.io#52207, merged on 2026-12-29. The library bits solar_mode (1), charging_aborted (2) and one_phase (12) are writable. Expect conflicts in `switch.py` with the parked remote control branch.
  - Write test on 2026-12-23 with the efy wallbox, firmware H20_2026_44, a car charging at 3,500 W and about 1,300 W of solar. It used the library's write methods. All three writes were acknowledged. All bits are back at their starting values.
  - Charging allowed (bit 2) works. Off: bit 3 cleared within 7 seconds and the power was 0 within 14. The bit stayed set until it was written back. On: charging resumed by itself after 4 seconds and was above 3,000 W after 46.
  - Solar mode (bit 1) works, and the bit stayed set. The power dropped to 1,375 W within 8 seconds. After about a minute, bit 12 (one phase) set itself without a write, and charging stopped. Writing bit 1 back cleared bit 12 too, and charging resumed after 3 seconds.
  - One phase (bit 12) depends on the wallbox setting **Phasen** on the power station's screen, which offers 1, 3 and Auto. With Auto, a write of 1 was undone by the power station within about 8 seconds, and in solar mode it set the bit by itself. With the setting on 3, a write of 1 held for the 75 seconds of the test, and writing it back worked too. Tapping 1 or 3 on the screen changes the bit within a second or two. The setting itself isn't in the control word, and the write in Auto didn't change it. Every change of the bit interrupts charging for up to about 20 seconds.
  - Only tested with a car that charges on one phase. How the bit affects a three-phase car wasn't measured.
  - The manual (2.80, chapter 3.1.8) marks bits 1, 2 and 12 as R/W for all five wallbox models. It has no bit for Auto, and the control word read the same with **Phasen** on 3 and on Auto. So Auto can't be set or read over Modbus.
  - Pull requests since 2026-12-23: home-assistant/core#199601 (`e3dc-wallbox-switches`) and home-assistant/home-assistant.io#52207 (`e3dc-wallbox-switches-docs`, against `next`). The core change also sets `action-exceptions` to `done`. The user tested the switches in a throwaway Home Assistant instance against the real power station.
  - home-assistant/core#199604 bumped `e3dc-ess-modbus` to 0.4.0 and was merged on 2026-12-23. Both switch pull requests were closed for it because of the limit of 5 open pull requests, and are open again. home-assistant/core#199601 is rebased on `dev` and its tests use `WallboxControl` and `WALLBOX_0_CTRL` from the library. Both are ready for review since 2026-12-28. For the next time: GitHub refuses to reopen a pull request whose branch was force-pushed while it was closed, so reopen first and rebase after.
- [x] Check how the wallbox reports a connected car. The wallbox is an efy, earlier notes wrongly called it an Easy Connect. Done on 2026-12-23: the Charging, Type 2 plug and wallbox power readings are right once the power station has the right wallbox model configured. No fix and no docs limitation needed.
  - Read on 2026-12-17 with a car plugged in and charging, firmware H20_2026_44, power station at 192.168.0.45. `WallBox_0_CTRL` (40088) read 0x1021: bits 0 (available), 5 (Type 2 plugged) and 12 (one phase). Bit 3 (charging) stayed unset. 40078 (wallbox power) and 40080 (wallbox solar power) read 0. The charging showed up as house power, about 4,960 W, all from the grid. The root meter read about 3,750 W on L1, 1,240 W on L2 and 13 W on L3. That fits a car charging on one phase. Home Assistant's wallbox power sensors read 0 every day since 2026-12-04.
  - The E3/DC app showed the same on 2026-12-17: no wallbox power, and the charging counted as house consumption. So the power station itself doesn't see the charging, and the Modbus registers match what it knows.
  - The 2026-12-17 readings may not be valid. The user thinks the wrong wallbox model was configured in the power station until then, and has since changed it.
  - Read on 2026-12-23 after that change, with no car connected: 40088 read 0x0001, so only bit 0 (available) is set. Bits 5 (Type 2 plugged) and 12 (one phase) are now clear. 40078 and 40080 read 0, as expected without a car. Bit 5 was set without a car under the old configuration, so the Type 2 plug sensor probably needs no fix.
  - Logged on 2026-12-23 while plugging in a car: 40088 went from 0x0001 to 0x0021 (bit 5, plugged) at 10:37:59 and to 0x0029 (bit 3, charging) 4 seconds later. 40078 rose to about 3,500 W within a minute, 40080 read 170 to 480 W, and house power stayed at its usual level of 600 to 1,200 W.
  - For the one-phase switch: bit 12 stayed clear, but the root meter showed the load on L1 only (about 3,470 W). As far as the user knows, the car can only charge on one phase. So the bit is a setting and doesn't show how many phases the car uses. The power station's own interface has buttons for 1 and 3 phases with this wallbox.
- [x] Correct "The integration only reads from the power station. It can't change its settings or control the battery." in the docs on `next`. It's wrong since the wallbox switches. `current` was merged into `next` on 2026-12-29, so `next` has the sentence now. Done in home-assistant/home-assistant.io#52380, merged on 2026-12-30.
- [x] Document tracking wallbox energy in the docs section "Energy dashboard", which is on `next` too since 2026-12-29: create the energy sensor from **Wallbox power** and add it as an individual device. It's one sensor for all wallboxes, because the power station reports no power per wallbox. **House power** doesn't include the wallbox: on 2026-12-23, grid, solar and battery supplied 5,678 W while house power was 2,167 W and wallbox power 3,511 W. So the docs must warn against using an energy sensor made from **House power** as the dashboard's home consumption when there's a wallbox. Done in home-assistant/home-assistant.io#52380, merged on 2026-12-30.
- [x] Leave "yet" out of the docs sentence about controlling the battery. home-assistant/home-assistant.io#52380 rewrites it without "yet".
- [x] The docs tier needs no PR. `plugins/integration_metadata.rb` sets `ha_quality_scale` from `source/_data/integrations/e3dc.json`, which the "Sync integration metadata with core dev" PRs copy from the core manifest. The `bronze` in the front matter on `current` is ignored. On 2026-12-16 the synced file said `silver` on both `next` and `current`. Platinum shows up after the next sync.
