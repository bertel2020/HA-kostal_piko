<p align="center">
  <img src="https://raw.githubusercontent.com/bertel2020/HA-kostal_piko/main/brands/logo.png" alt="Kostal Piko" width="340">
</p>

<h1 align="center">Kostal Piko</h1>

<p align="center">
  Home Assistant integration for Kostal Piko inverters – values from the inverter's web interface, fully configurable from the UI.
</p>

<p align="center">
  <a href="https://github.com/hacs/integration"><img src="https://img.shields.io/badge/HACS-Custom-41BDF5.svg" alt="HACS Custom"></a>
  <a href="https://www.home-assistant.io/"><img src="https://img.shields.io/badge/Home%20Assistant-Custom%20Integration-18BCF2.svg?logo=home-assistant&logoColor=white" alt="Home Assistant"></a>
  <a href="https://github.com/bertel2020/HA-kostal_piko/releases"><img src="https://img.shields.io/github/v/release/bertel2020/HA-kostal_piko?sort=semver&include_prereleases" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/bertel2020/HA-kostal_piko" alt="License"></a>
  <a href="https://github.com/bertel2020/HA-kostal_piko/actions/workflows/hassfest.yaml"><img src="https://github.com/bertel2020/HA-kostal_piko/actions/workflows/hassfest.yaml/badge.svg" alt="hassfest"></a>
  <a href="https://github.com/bertel2020/HA-kostal_piko/actions/workflows/hacs.yaml"><img src="https://github.com/bertel2020/HA-kostal_piko/actions/workflows/hacs.yaml/badge.svg" alt="HACS"></a>
  <a href="https://github.com/bertel2020/HA-kostal_piko/actions/workflows/tests.yaml"><img src="https://github.com/bertel2020/HA-kostal_piko/actions/workflows/tests.yaml/badge.svg" alt="Tests"></a>
</p>

<p align="center">
  <a href="https://buymeacoffee.com/bertel2020"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://ko-fi.com/bertel2020"><img src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://paypal.me/RobertoMartins"><img src="https://img.shields.io/badge/PayPal-donate-00457C?logo=paypal&logoColor=white" alt="PayPal"></a>
</p>

<p align="center"><em><a href="README.md">🇩🇪 Deutsche Version</a></em></p>

A UI-configurable Home Assistant custom integration for **Kostal Piko inverters of the first generation (PIKO 3.0–10.1)** with a web interface (not PIKO IQ / PLENTICORE plus). It reads the values of the inverter's web interface (`/index.fhtml`) with its own asynchronous client (reading the pages is based on the [`kostalpiko`](https://github.com/rcasula/kostalpiko) library, see [Acknowledgements](#acknowledgements)) and exposes them as `sensor` entities. The integration uses a config flow, a shared `DataUpdateCoordinator` and typed sensors with `device_class` and `state_class` – so long-term statistics and the Energy dashboard work.

This project builds on [rcasula/kostalpiko-homeassistant](https://github.com/rcasula/kostalpiko-homeassistant) (see [Acknowledgements](#acknowledgements)). Entity IDs and `unique_id` of the existing sensors are unchanged, so the integration can be swapped without losing history or statistics (see [Switching from the upstream repository](#switching-from-the-upstream-repository)).

## Requirements

- Home Assistant **2025.8.0** or newer.
- A Kostal Piko inverter whose web interface is reachable on the network (default login: user `pvserver`, password `pvwr`).

## Supported devices

This integration is meant for the **first generation of Kostal Piko inverters**, the classic Piko series **PIKO 3.0 to 10.1** (e.g. the PIKO 10.1). These devices have the older web interface ("PV Webserver" with the pages `index.fhtml`, `BA.fhtml` and `Solar2.fhtml`, default login `pvserver` / `pvwr`) that is read here. It is tested with a **PIKO 10.1** with three strings. The tests also cover sample pages of devices with one to three strings and one to three phases.

**Not supported** are devices with a different interface:

- **PIKO IQ and PLENTICORE plus** (newer generation with a modern web interface and a JSON/Modbus interface). Use the Home Assistant core integration [Kostal Plenticore Solar Inverter](https://www.home-assistant.io/integrations/kostal_plenticore/) for these.
- **Other models with a modern web application**, such as the **PIKO 17** (according to a report in the original repository), and the **PIKO 10–20** series.
- The **Kostal Smart Energy Meter (KSEM)** and other Kostal devices that are not inverters of this series.

For very old devices (e.g. a PIKO 8.3 from 2008) it is unclear whether they have the same structure. If in doubt, look at the web interface: if it shows the plain page with current power, total and daily energy (`/index.fhtml`), it fits this integration.

If the integration does not recognise the pages of an inverter, the setup reports "This inverter is not supported". Please open an [issue](https://github.com/bertel2020/HA-kostal_piko/issues) and attach the pages `index.fhtml` and `Solar2.fhtml` (save them in the browser and remove the serial number first). The script `scripts/check_inverter.py` also reads an inverter without Home Assistant.

## Installation

### Via HACS (recommended)

[![Open the HACS repository in My Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=bertel2020&repository=HA-kostal_piko&category=integration)
[![Add Kostal Piko via My Home Assistant](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=kostal)

1. Use the first button to open the Kostal Piko repository in HACS.
2. Download **Kostal Piko** and restart Home Assistant.
3. Use the second button to add the integration. Alternatively, in Home
   Assistant open **Settings → Devices & Services → Add Integration →
   Kostal Piko**.

If the first button doesn't work, add `https://github.com/bertel2020/HA-kostal_piko`
under HACS → **Integrations → Custom repositories** with category
**Integration**.

### Manual

Copy the `custom_components/kostal` directory to
`/config/custom_components/kostal` and restart Home Assistant.

## Setup

Settings → Devices & Services → Add Integration → **Kostal Piko**.

1. **Name** (default `Kostal Piko`): becomes the title of the integration (`kostal_piko`) and the prefix of all entity IDs.
2. **Host**: address of the inverter **including** the protocol, e.g. `http://192.168.1.50`.
3. **Username / password**: login of the web interface (default `pvserver` / `pvwr`).

The next step is the choice of **sensors**. Everything your inverter provides is preselected (for example only the strings and phases that exist). The own-consumption (BA) sensors are only preselected if the inverter reports values for them. The sensors are grouped (power and energy, solar generator, grid, own consumption). Deselect what you do not want.

The last step, **Plant data**, is optional: the **installed power per string** in Wp and the **maximum output power** (throttled AC power) in W. Leave a string you do not use empty (e.g. the third input of a three-string inverter); it then counts as unused. If you enter values, the *Utilization* and *Specific yield* sensors are created automatically. You can change the values later via **Configure** (all three string fields are always shown there). If you enter a maximum output power or a string power there for the first time, the matching sensor is added as well; if you deselect it later, it stays deselected.

The connection (including the credentials) is checked when saving. If the inverter is unreachable or the credentials are wrong, an error is shown. The same inverter cannot be added twice; its serial number is used as identifier.

The selection of sensors, the **plant data** and the **update interval** (10 to 600 seconds, default 30) can be changed later with the **Configure** button of the integration. The integration then reloads; existing sensors keep their entity IDs. The inverter needs about 1 second per page and is not a fast server; values below 10 seconds make no sense.

Host, username and password can be changed via ⋮ → **Reconfigure** without deleting the integration. If the new address belongs to a different inverter (different serial number) the change is rejected. Entities and history are kept.

If the inverter is unreachable when Home Assistant starts, Home Assistant retries the setup automatically.

## Entities

One **device** (named after the title, manufacturer Kostal, model and serial number from the inverter) is created with the selected sensors. The entity ID is built from title and sensor name, so with the default settings it is `sensor.kostal_piko_<name>`. The **displayed names** are translated (English and German, e.g. "Aktuelle Leistung" for "Current power"). Entity IDs always stay English and do not change, not even for existing entities.

| Sensor | Entity ID | Unit | Description |
|---|---|---|---|
| Current power | `sensor.kostal_piko_current_power` | W | Current AC power |
| Total energy | `sensor.kostal_piko_total_energy` | kWh | Total yield |
| Daily energy | `sensor.kostal_piko_daily_energy` | kWh | Daily yield |
| String 1/2/3 voltage | `sensor.kostal_piko_string_1_voltage` … | V | DC voltage per string |
| String 1/2/3 current | `sensor.kostal_piko_string_1_current` … | A | DC current per string |
| L1/L2/L3 voltage | `sensor.kostal_piko_l1_voltage` … | V | Grid voltage per phase |
| L1/L2/L3 power | `sensor.kostal_piko_l1_power` … | W | Power per phase |
| Status | `sensor.kostal_piko_status` | – | Operating state as text (e.g. "Einspeisen (MPP)") |
| Solar generator power | `sensor.kostal_piko_solar_generator_power` | W | Solar generator power (BA sensor required) |
| Consumption phase 1/2/3 | `sensor.kostal_piko_consumption_phase_1` … | W | Consumption per phase (BA sensor required) |
| String 1/2/3 power | `sensor.kostal_piko_string_1_power` … | W | **Calculated:** voltage × current per string |
| DC power | `sensor.kostal_piko_dc_power` | W | **Calculated:** sum of the string powers |
| Efficiency | `sensor.kostal_piko_efficiency` | % | **Calculated:** AC power ÷ DC power |
| Utilization | `sensor.kostal_piko_utilization` | % | **Calculated:** AC power in percent of the maximum output power (plant data required) |
| Specific yield | `sensor.kostal_piko_specific_yield` | kWh/kWp | **Calculated:** daily energy per installed kWp (plant data required) |

Entity IDs are in English regardless of the UI language. Home Assistant assigns the entity ID once when the entity is first created and keeps it afterwards.

### Calculated sensors

The three calculated values do not come directly from the inverter but are derived from the string values. They replace template sensors that do the same calculation in `configuration.yaml` or as a helper.

- **String N power** = voltage × current, rounded to whole watts. If the inverter has fewer than three strings the value is "unknown".
- **DC power** = sum of the existing string powers.
- **Efficiency** = AC power ÷ DC power × 100, rounded to one decimal, **averaged over the last 5 minutes**: the sum of the AC powers is divided by the sum of the DC powers, so periods with high power count more. A single reading is imprecise because the currents are rounded to 0.01 A and the AC and DC values are not measured at the same moment (the value of a single poll varies by several percent when the irradiation changes). Without DC input (standby, night) the value is 0 %. It drops to 0 % 5 minutes after the last value with DC input.
- **Average power 15 min** = mean of the polled AC power over the last 15 minutes, rounded to whole watts. It matches a statistics helper (mean, 15 minutes) on `current_power` and can replace it. The latest value is kept even after a longer pause.
- **Utilization** = AC power ÷ maximum output power × 100, rounded to one decimal. Without a maximum output power the value is "unknown".
- **Specific yield** = daily energy ÷ installed power in kWp (sum of the string values you entered), rounded to two decimals. Strings without a value do not count; with no value at all the sensor is "unknown".

### Lovelace card

The integration ships its own card and loads it automatically, you do not have to add a resource. If it does not show up after an update, clear the browser cache or hard-reload the page.

```yaml
type: custom:kostal-piko-card
```

The card shows the current power as a ring (the maximum is the configured maximum output power), key figures, the power history, the strings as a share of their installed power and the phases. Strings without installed power (Wp) are hidden as soon as at least one string has a value (see **Plant data**). Without plant data all strings are shown relative to each other.

| Option | Default | Description |
|---|---|---|
| `prefix` | `sensor.kostal_piko` | Prefix of the entity IDs; change it if your title differs |
| `main` | `ring` | Main display: `ring`, `bar` or `number` |
| `color` | `amber` | `amber`, `teal`, `blue`, `purple`, `green` or a CSS color |
| `show` | all | List of `kpis`, `history`, `strings`, `phases` |
| `details` | `false` | Voltage and current for strings and phases |
| `show_outage` | `true` | Notice "No connection since …" and a colored band in the history while the inverter does not answer |
| `history_hours` | `24` | Period of the history in hours |
| `max_power` | `10000` | Maximum of the ring if no maximum output power is set |
| `price` | – | Price per kWh; shows today's savings |
| `co2_factor` | `380` | g CO₂ per kWh of grid power for the avoided CO₂ |
| `name` | `Kostal Piko` | Title of the card |

All options can also be set in the card's **visual editor** (entity picker, main display, color, blocks, details). A free CSS color works only in YAML. In the power history, hovering (or tapping) shows the time and power of the nearest data point.

Blocks whose sensors are not created (e.g. efficiency) are not shown.

### Diagnostics

Under Settings → Devices & Services → Kostal Piko → ⋮ → **Download diagnostics** you get a JSON file with the state of the integration and the current sensor values. Host, username, password and serial number are redacted. It is well suited for bug reports.

### Behaviour on failure

All sensors are updated by a shared coordinator at the configured interval (default 30 seconds, one request per interval, not per sensor). If the inverter does not respond once or twice, the sensors keep their last value. If polls fail **for about 90 seconds** (three in a row with the default interval, fewer with a longer interval), all sensors become **"unavailable"** and one error is written to the log. As soon as the inverter responds again the sensors become available and the recovery is logged once. This way no sensor presents stale values as current. A failure of the optional BA sensor does not make the other values unavailable.

**Outage alert:** If the inverter does not respond for **30 minutes**, the binary sensor `binary_sensor.kostal_piko_problem` (device class "problem") turns on and a notice appears under Settings → System → Repairs. Both disappear as soon as the inverter responds again. The binary sensor stays available during the outage, so you can use it as the trigger of an automation that sends a phone notification (state `on`). The repair notice itself does not send a notification. The inverter stays reachable at night, so the alert applies around the clock.

In standby (at night) the inverter is reachable and reports the status "Aus" (off); the sensors stay available.

### BA sensor

The sensors *Solar generator power* and *Consumption phase 1/2/3* require a Kostal BA sensor (household consumption metering). If the BA page of the inverter only returns zeros the sensors show 0 W; if it returns no values they are "unknown".

## Switching from the upstream repository

If you use the repository `rcasula/kostalpiko-homeassistant` in HACS:

1. Create a **backup** in Home Assistant.
2. In HACS switch the repository to `bertel2020/HA-kostal_piko` (remove the old repository, add the new one as a custom repository and download **Kostal Piko**) and restart Home Assistant.
3. Check that the existing `sensor.kostal_piko_*` keep delivering values. **No** entities with a `_2` suffix should appear: names, `unique_id` and device are unchanged.

## Removal

Settings → Devices & Services → **Kostal Piko** → ⋮ → **Delete**. This removes the entities and the device from Home Assistant; history is kept according to the recorder settings. Afterwards the integration can be uninstalled in HACS via ⋮ → **Remove**. For a manual installation, delete the `custom_components/kostal` directory once no entries are left.

## YAML setup removed

The former setup via a `kostal:` block in `configuration.yaml` is no longer supported. Existing entries created through the UI or the earlier import keep working.

## Changelog

See [CHANGELOG.en.md](CHANGELOG.en.md).

## Acknowledgements

A heartfelt **thank you to [@rcasula](https://github.com/rcasula)**, the author of the original integration [kostalpiko-homeassistant](https://github.com/rcasula/kostalpiko-homeassistant). Without their work this project would not exist – it is based on their code and their idea of bringing Kostal Piko inverters into Home Assistant.

Reading the inverter pages comes from the [`kostalpiko`](https://github.com/rcasula/kostalpiko) library (MIT licence) and thus from **Tafkas** ([KostalPikoPy](https://github.com/Tafkas/KostalPikoPy)), **Giel Janssens** ([gieljnssns](https://github.com/gieljnssns/KostalPyko)) and the other contributors (maubreville, rcasula, britiger, Abildgren). Origin and licence text are in the file [NOTICE](NOTICE). Many thanks for that, too!

Thanks as well to [@m-rossi](https://github.com/m-rossi) for their contributions to the upstream project (daily energy for the Energy dashboard, adaptations to new Home Assistant versions, `state_class`/`device_class` of the sensors) and to everyone else who reported issues and contributed improvements there.

## Disclaimer

This is an independent, community-developed integration. It is not affiliated with Kostal and is neither supported nor endorsed by the manufacturer. It is provided **"as is", without warranty of any kind**; use it at your own risk. The integration only reads values and never writes anything to the inverter.

## Trademarks

"Kostal" and "Piko" as well as all other product and company names mentioned in this repository are trademarks or registered trademarks of their respective owners. They are mentioned solely to describe which hardware this integration is compatible with. "Home Assistant" is a trademark of the Open Home Foundation.

## Copyright & Licence

Copyright © 2026 bertel2020. Licensed under the [MIT License](LICENSE).

Originally derived from [rcasula/kostalpiko-homeassistant](https://github.com/rcasula/kostalpiko-homeassistant) (see [Acknowledgements](#acknowledgements)). The original repository contains no licence file.
