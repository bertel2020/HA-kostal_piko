# Changelog

*[🇩🇪 Deutsche Version](CHANGELOG.md)*

## 2.8.3 – 2026-12-03

**Fixed**
- **Card editor:** It no longer throws an error when states change while the editor is open, and picks up new values and the language right away.
- **Card:** Without a valid status (e.g. with `show_outage: false` while the inverter is down) there is no status chip with the raw text "unavailable" any more.
- **Card, narrow widths:** Labels and values no longer overlap. At phone width the ring is smaller, in narrow columns the ring and the figures are stacked. In the sections layout the card cannot be made narrower than half a section.
- **Configure:** If you enter a maximum output power or a string power there for the first time, the *Utilization* or *Specific yield* sensor is now added, as during the initial setup. Deselected sensors do not come back while their values were already set.
- **Reconfigure:** The host example is shown below the field, as during setup, instead of in the label.
- **README:** The statement about English names now refers to the entity IDs; the displayed sensor names are translated.

## 2.8.2 – 2026-11-30

**Fixed**
- **Standby:** If the inverter shows the placeholder "x x x" for total or daily energy, these two sensors are now "unknown" instead of 0. The total energy no longer drops to 0 and the Energy dashboard shows no false spike. Power and voltages stay at 0 in standby.
- **Setup:** An unexpected error now reports "Unexpected error" instead of "Could not connect", with details in the Home Assistant log.

## 2.8.1 – 2026-11-23

**Fixed**
- **Card:** Labels, units and secondary text derive their grey from the main text, so the contrast to the values holds in themes whose secondary color is almost as dark as the text. The status chip is easier to read with light status colors, and the voltage and current lines of the strings are smaller and calmer.
- **Card:** It now finds the sensors through the device of the "Current power" sensor instead of relying on the prefix alone. If the sensors have other entity IDs (e.g. `sensor.technik_kostal_piko_efficiency` with an area name in front), efficiency, average, utilization, specific yield and the string powers show up again.

## 2.8.0 – 2026-11-22

**New**
- **Outage alert:** If the inverter does not respond for 30 minutes, the new "Problem" binary sensor turns on and a notice appears under Repairs, which disappears by itself when the inverter is back. The binary sensor can be used to send a notification to your phone.
- **Card, new design:** Clearer typography (uppercase labels, small grey units), fewer divider lines, a color gradient behind the ring and key figures, tiles with icons, a thinner ring (dashed at night), a taller history with guide lines and a peak pill, and a status chip with a dot.
- **Card, outage state:** If the inverter does not answer, the card shows "No connection since …", a dashed ring in the warning color and a colored band in the history. It can be turned off with `show_outage: false` (or in the editor).

**Fixed**
- **Card:** If the power history has no values (e.g. during an outage or overnight), the line no longer connects the gap diagonally. It stays at 0 and steps up where data resumes.

## 2.7.0 – 2026-11-17

**New**
- **Card:** At night it shows a summary (peak today, last active) instead of zero values. The history is taller, with a gradient fill and a peak marker, and the time axis shows the weekday and "Now". The ring has a gradient with a sun or moon symbol, and each string has its own color shade. The bottom row shows total energy, avoided CO₂ (`co2_factor`) and, with `price`, today's savings.

**Fixed**
- **Card:** The empty tooltip box below "Power history" is no longer shown.

## 2.6.1 – 2026-11-13

**Fixed**
- **Card:** it only re-renders when its own entities change (the tooltip no longer freezes). On touch devices the dashboard can be scrolled again across the history. The color is escaped, and cleared fields in the editor fall back to the defaults instead of breaking the card.
- **Credentials:** the password is masked when changing the connection and when signing in again, and no longer pre-filled when changing it. An entry without `http://` is accepted as host.
- **Sensors:** deselected sensors no longer stay behind as orphaned entities. If the BA page keeps failing, the consumption sensors become unknown after the usual time instead of keeping the last value.

## 2.6.0 – 2026-11-06

**New**
- **Visual editor** for the Lovelace card: entity picker, main display, color, blocks, details, history period and ring maximum.
- **Mouseover in the power history:** cursor line, dot and tooltip with time and power (also by tap).

## 2.5.0 – 2026-11-06

**New**
- **Own Lovelace card** `custom:kostal-piko-card`: ring, key figures, history, strings and phases, with options for the main display, color, blocks and details. The integration loads it itself. Strings without installed power are hidden.
- The string power sensors carry the attribute `installed_power`, *Current power* and *Utilization* the attribute `max_output_power` (only with plant data).

**Changed**
- The integration now depends on `frontend` and `http` (for the card).

## 2.4.0 – 2026-11-06

**New**
- **"Plant data" step** in setup and under **Configure** (optional): installed power per string in Wp and maximum (throttled) output power in W. An empty string counts as unused.
- **Sensor "Utilization"** (`sensor.kostal_piko_utilization`): AC power in percent of the maximum output power.
- **Sensor "Specific yield"** (`sensor.kostal_piko_specific_yield`): daily energy in kWh per installed kWp.

**Changed**
- **Efficiency is 0 % without DC power** instead of "unknown" (night, standby).

## 2.3.0 – 2026-11-04

**New**
- **Sensor "Average power 15 min"** (`sensor.kostal_piko_average_power_15_min`, optional): mean of the AC power over the last 15 minutes, replaces a statistics helper on `current_power`.

**Changed**
- **Setup in two steps:** the connection first, then the choice of sensors. What the inverter provides is preselected (only existing strings and phases; BA sensors only if values are reported). The sensors are grouped and show readable names (also under **Configure**), the password field is hidden and the fields have help texts. Existing entries stay unchanged.
- **Sensor names translated** (German and English, e.g. "Aktuelle Leistung"). Only the displayed name changes, entity IDs and `unique_id` stay the same, also for new installations with a German interface. Names you set yourself are kept.

## 2.2.0 – 2026-11-04

**New**
- **Own client** (`client.py`) instead of the `kostalpiko` library: asynchronous through Home Assistant's HTTP connection, without private methods and without a version limit. Reading the pages is based on `kostalpiko` (MIT, see [NOTICE](NOTICE)). Tested with sample pages of five layouts and the pages of a real PIKO 10.1.
- **Wrong passwords are detected** (HTTP 401): setup shows "Invalid username or password", during operation Home Assistant starts a **re-authentication** instead of logging errors forever.
- **Script `scripts/check_inverter.py`** reads an inverter with the client and prints all values (the password is asked for).

**New (continued)**
- **Adjustable update interval** (10 to 600 seconds, default 30) via **Configure**. The time until "unavailable" stays at about 90 seconds regardless of the interval.

**Changed**
- **Unsupported inverters** are reported clearly during setup ("This inverter is not supported", with a hint to open an issue) instead of "could not connect". For this the setup also reads the main page. The log message of a failed update no longer claims that the inverter is unreachable.
- **Efficiency smoothed:** It is averaged over the last 5 minutes (sum AC ÷ sum DC) instead of being calculated from a single poll, which varied by several percent when the irradiation changed.
- Dependency `lxml` instead of `kostalpiko`. Minimum Home Assistant **2025.8.0** (the options flow reloads the integration itself).
- An unknown page structure (different number of values) is reported as an error instead of silently returning "unknown".
- The BA sensors show the values returned by the inverter (e.g. 0 W) instead of the text "No BA sensor installed".

## 2.1.0 – 2026-11-04

**New**
- **Calculated sensors:** *String 1/2/3 power* (voltage × current per string), *DC power* (sum) and *Efficiency* (AC ÷ DC in %). They replace matching template sensors. Without DC input (standby) efficiency is "unknown" instead of 0 %.
- **Reconfigure:** host and credentials can be changed without deleting the integration (rejected for a different serial number). Entities and history are kept.
- **Diagnostics download** (host, username, password and serial number redacted) and `PARALLEL_UPDATES`.
- **Options flow:** The monitored sensors can be changed afterwards via **Configure** without deleting the integration. Entity IDs are kept.
- **Translations:** German and English for setup, options and error messages.
- **Tests:** Automated tests against Home Assistant 2026.10.4 (config flow, options flow, setup, unload/reload, preservation of existing entities, calculations).

**Changed**
- **Outages are detected:** After three failed polls in a row (~1.5 minutes) the sensors become "unavailable" instead of showing stale values; outage and recovery are each logged once. The `kostalpiko` library swallows network errors, so the inverter pages are now requested directly (`kostalpiko` limited to `>=0.6,<0.7`). Before this change sensors kept showing the last value during an outage.
- **Shared `DataUpdateCoordinator`** (30 s) instead of a throttled request per sensor. The sensors use the native sensor API (`native_value`, `native_unit_of_measurement`) with a real `device_class` and `state_class` instead of attributes. Entity ID, name, `unique_id` and device are unchanged.
- **Setup at startup:** If the inverter is unreachable, Home Assistant retries automatically. Before, the integration stayed without sensors until reloaded manually.
- **Serial number as entry identifier:** the same inverter cannot be added twice. Existing entries receive it on their next start.
- **Metadata:** `iot_class: local_polling`, `integration_type: device`, correct documentation and issue links; minimum Home Assistant 2024.12.0.

**Fixed**
- **Connection check in the config flow** detected neither an unreachable inverter nor wrong credentials and created the entry anyway.
- **Stuck updates:** a single network error could block all further updates until restart.
- **Reload/unload:** the sensor platform was not unloaded; reloading could create duplicate entities.
- **BA sensors** returned the text "No BA sensor installed" as the state of power sensors; now "unknown".
- Error in the host check for entries without a host in their data.

**Removed**
- The YAML setup via a `kostal:` block in `configuration.yaml`. Existing entries keep working.
