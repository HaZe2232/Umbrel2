# Home Assistant config

Reference copies of config that lives in Home Assistant. The live versions are
edited in the HA UI; these files are here so the work isn't lost.

| File | What it is | Where it lives in HA |
|---|---|---|
| `master_bedroom_blinds.yaml` | Evening blinds schedule: 8:30 PM halfway (Slider 62%, blinds already down left alone), 10:15 PM close. Both skip while a blind is at an odd position (±15%; Back Right counts as open from 80%). | Automation *Master Bedroom Blinds Schedule* |
| `master_bedroom_blinds_morning.yaml` | 9:00 AM open, no conditions, with a retry 90 s later for any blind that stopped short. | Automation *Master Bedroom Blinds Morning Open* |
| `slider_close_prompt.yaml` | Hourly 10 PM–5 AM phone prompt (iPhone 18 Pro Max) to close the Slider if it's open; closes it anyway after 15 minutes with no answer. | Automation *Slider Close Prompt* |
| `rheem_emergency_heat.yaml` | Emergency Heat switch for the Rheem (heats until the master bedroom sensor (not the hallway thermostat) reaches the *Rheem Emergency Heat Temperature* by driving the Rheem heat setpoint, restores the normal setpoints when it ends, and writes thermostat STATMODE=5 via the esphome-econet `write_enum` action; turning it off returns the system to the mode it was in before) and the automation that clears its flag when the mode changes elsewhere. | Switch *Rheem Emergency Heat*, automation *Rheem Emergency Heat Ended Elsewhere* |
| `rheem_compressor_started_alert.yaml` | Logbook entry + quiet iPhone note every time the heat pump compressor starts; time-sensitive if it starts during Emergency Heat. | Automation *Rheem Compressor Started Alert* |
| `rheem_subcooling_alert.yaml` | Live subcooling for the upstairs heat pump (R-410A table on the high-side pressure minus liquid-line temperature; unavailable when the compressor is off or defrosting), and an iPhone alert with pressure, valve position, speed and outdoor temperature if it stays above 25 °F for 5 minutes (2-hour cooldown). | Sensor *Rheem ODU subcooling*; automation *Rheem master: high subcooling alert* |
| `rheem_odu_link_monitor.yaml` | Detects when the outdoor unit stops sending data for over 2 minutes (the cause behind the A006_C ODU Communication Failure alarms); logs each dropout with what the system was doing, and when it comes back, with how long it lasted, plus a quiet iPhone note each time. | Binary sensor *Rheem ODU Link*, helper *Rheem ODU Link Lost At*, automation *Rheem ODU Link Monitor* |
| `rheem_mode_verification.yaml` | Confirms every Rheem mode change (Heat, Cool, Heat/Cool, Fan Only, Off, Emergency Heat) really reached the thermostat, re-sending up to 3 times and alerting if not; every 10 minutes reads the thermostat's real mode (shown as "Thermostat's real mode" on the dashboard, including Emergency Heat) and keeps the Emergency Heat switch in step. | Scripts *Rheem Read Thermostat Mode*, *Rheem Verify Thermostat Mode*; automations *Rheem Mode Change Verify*, *Rheem Thermostat Mode Check*; helper *Rheem Thermostat Mode Actual*; sensor *Rheem Thermostat Mode* |
| `rheem_bedroom_control.yaml` | Whole Rheem system follows the master bedroom sensor: Heat / Cool / Heat/Cool setpoints = bedroom target + (hallway − bedroom), updated every 5 min in small steps; a *Master Bedroom Thermostat* that shows the bedroom temperature and sets bedroom targets (Emergency Heat keeps its own bedroom control). | Thermostat *Master Bedroom Thermostat*; script *Rheem Apply Bedroom Setpoints*; automation *Rheem Follow Bedroom Sensor*; helpers *Rheem Bedroom Heat/Cool Temperature* |
| `rheem_setpoint_rounding.yaml` | Keeps both Rheems' heat/cool setpoints on whole or half degrees (rounds anything else to the nearest 0.5 °F, 10 s after the last change), so the dashboards' 0.5 °F steps always land on .0/.5. | Automation *Rheem Round Setpoints To Half Degree* |
| `rheem_downstairs_emergency_heat.yaml` | Emergency Heat for the downstairs Rheem, built like the upstairs one: a switch that saves the normal setpoints, sets the heat setpoint to the *Downstairs Emergency Heat Temperature* (downstairs thermostat's own sensor; no working downstairs room sensor), writes STATMODE=5 and confirms it took; turning it off returns to the previous mode and restores the setpoints. Includes the downstairs mode verification (re-send up to 3 times + alert) and a 10-minute real-mode check that keeps the switch in step. | Switch *Rheem Downstairs Emergency Heat*; scripts *Rheem Downstairs Apply Emergency Heat Temperature*, *… Read Thermostat Mode*, *… Verify Thermostat Mode*; automations *Rheem Downstairs Emergency Heat Ended Elsewhere*, *… Temperature Changed*, *… Ended Restore Setpoints*, *Rheem Downstairs Mode Change Verify*, *Rheem Downstairs Thermostat Mode Check*; sensor *Rheem Downstairs Thermostat Mode* |
| `rheem_heat_pump_cold_lockout.yaml` | Both Rheems go furnace-only when the Ambient station has read below 40 °F for 15 minutes (heat pump lockout 54 / furnace lockout 56), and back to 40 / 44 once it is above 42 °F for 15 minutes or the station is offline. Stops the 3–4 minute heat pump runs caused by the units' outdoor sensors reading up to ~6 °F high in the sun. Writes in a safe order with retries, an hourly re-check, and an iPhone alert if a write won't take. | Automation *Rheem: furnace only below 40°F outside*; threshold helper *Outdoor too cold for heat pumps*; on the Master Bedroom and Downstairs dashboards (Climate, under *Thermostat's real mode*) a tile shows *Furnace only (below 40°F outside)* or *Heat pump allowed* with the outdoor temperature, from that unit's heat pump lockout (≥54 = furnace only) |
| `rheem_fan_only_start_speed.yaml` | Master Rheem: when Fan Only starts, sets the fan to the *Rheem Fan Only start speed* (Speed 3) instead of the Low the thermostat picks on its own (it won't keep Automatic in Fan Only). Only on entering Fan Only; a speed picked afterwards stays, nothing is remembered, Heat/Cool/Off stay on Automatic. | Automation *Rheem master: Fan Only starts at Speed 3*; helper *Rheem Fan Only start speed* |
| `lifx_spot_zones_shell_command.yaml` | `shell_command.lifx_spot_zones` — sets zone 1/2/3 of every LIFX Spot to exact colours. HA's built-in LIFX integration only scatters a palette across Spot zones; this calls `set_matrix_colors` directly via the `lifx` library HA ships. | Bottom of `configuration.yaml` (needs a restart the first time `shell_command:` is added) |

## Garden LIFX zone controls (UI-created, not in files)

- Helpers: `input_select.garden_zone_{1,2,3}_color`, `input_select.garden_all_zones_color`,
  `input_number.garden_zones_brightness`, `input_select.garden_gradient_picker`,
  `input_number.garden_gradient_hue`, `input_number.garden_gradient_end_hue`, `light.garden_spots` (group).
- Scripts: *Garden: Paint Zone Colors* (named colours → zones), *Garden: Paint Gradient*
  (LIFX-app-style Contrast/Adjacent/Bold/Complementary/Tints/Custom from a base hue).
- Automations: *Garden: Apply Zone Colors*, *Garden: All Zones Color*, *Garden: Apply Gradient*
  repaint the spots whenever a helper changes.
- Dashboard: *Master Bedroom* → Garden Lights section.

## Slider keep-open flag (UI-created)

- `input_boolean.slider_keep_open_tonight`: turned on by choosing *Leave open* on the
  phone prompt; the 10:15 PM close skips the Slider while it's on. Cleared when the
  prompt closes the Slider and by the 9 AM open.

Gotcha: values passed to the shell command are wrapped in single quotes in the scripts,
because HA otherwise parses `"185,100,100,3500"` into a list and the arguments split.

## Downstairs dashboard (UI-created)

- Dashboard *Downstairs* (`/downstairs-home`), laid out like *Master Bedroom*: header line,
  badges (downstairs temperature/humidity, outside, rain, lightning), a Climate section for
  the downstairs Rheem (`climate.rheem_downstairs_hvac`, esphome-econet bridge
  `rheem-downstairs`: thermostat card, 24 h temperature/humidity trends, HVAC status, fan
  mode, bridge/alerts/latest alarm/Wi-Fi), Living Room media, Weather and Nowcast.
- Template sensor `sensor.rheem_downstairs_downstairs_temperature` ("Downstairs Temperature",
  on the Rheem Downstairs device) = `state_attr('climate.rheem_downstairs_hvac', 'current_temperature')`,
  so the downstairs reading has history for the badge, header and trend tile.
- Matching sensors on both Rheems: each bridge has *ODU subcooling* and *ODU Link*
  (`sensor.rheem_downstairs_odu_subcooling`, `binary_sensor.rheem_downstairs_odu_link`,
  copies of the upstairs ones), and upstairs has *Hallway Temperature*
  (`sensor.master_bedroom_rheem_hallway_temperature` = the upstairs thermostat's own
  reading), the counterpart of *Downstairs Temperature*. The subcooling alert, ODU link
  monitor and compressor-started alert each have a downstairs copy; notification titles
  say *upstairs* or *downstairs*.
- Note: in the Rheem EcoNet cloud integration the names are swapped — `climate.downstairs_therm`
  ("Downstairs Therm") is the upstairs system and `climate.thermostat` is downstairs.

## Thermostat step size (configuration.yaml)

Both dashboards' thermostat cards step in 0.5 °F. The esphome-econet bridges report a
0.3 °F step and the template thermostat defaults to whole degrees, so `configuration.yaml`
overrides the attribute (backup of the previous file: `configuration.yaml.bak`), then
`homeassistant.reload_core_config` (no restart):

```yaml
homeassistant:
  customize:
    climate.master_bedroom_thermostat:
      target_temp_step: 0.5
    climate.master_bedroom_rheem_hvac:
      target_temp_step: 0.5
    climate.rheem_downstairs_hvac:
      target_temp_step: 0.5
```

## HomeKit Bridge for Siri (UI-created, Dec 2026)

- Integration *HomeKit Bridge* ("HASS Bridge:21064"), bridge mode, **include** list only
  (it first went in with every domain and hit Apple's 150-accessory limit):
  - `climate.master_bedroom_thermostat` (the bedroom-following thermostat, as a Thermostat
    accessory; the raw `climate.master_bedroom_rheem_hvac` is left out on purpose, because the
    bedroom-control script would overwrite any setpoint Siri wrote to it)
  - `climate.rheem_downstairs_hvac` (Thermostat accessory)
  - `switch.master_bedroom_rheem_emergency_heat`, `switch.rheem_downstairs_emergency_heat`
  - `humidifier.whole_home_home_whole_home_e130w` (AprilAire E130W, via AprilAire Cloud)
  - `cover.honeycombblind_0001`–`0004` (Back Left, Back Middle, Back Right, Slider)
  - `cover.left_window_curtain` and the four corrected bathroom shade templates
    (`cover.middle_left_window_bathroom_middle_left`, `cover.middle_window_bathroom_middle`,
    `cover.middle_right_window_bathroom_middle_right`, `cover.right_window_bathroom_right`;
    their raw localtuya covers run backwards and stay out)
  - `light.garden_spots` (group; the individual spots are left out)
- Renamed for Siri (display names only, entity IDs unchanged): Tuya devices *Middle Left /
  Middle / Middle Right / Right Window* -> *Bathroom Middle Left / Middle / Middle Right / Right
  Shade*, with the template cover as each device's main entity; AprilAire device -> *Dehumidifier*;
  `climate.rheem_downstairs_hvac` -> *Rheem Downstairs Thermostat*.
- Rooms are set in the Apple Home app (HomeKit Bridge cannot set them).

## DNS fallback turned off (Supervisor DNS plugin, Dec 2026)

UniFi Insights showed 10,000+ blocked flows from `homeassistant` to `1.0.0.1` and
"ping2.ui.com (1.1.1.1)", service DNS over TLS, blocked by the IoT network's `dns`
firewall policy. UniFi just labels Cloudflare's 1.1.1.1 as ping2.ui.com; nothing in
HA talks to Ubiquiti. The HA DNS plugin (CoreDNS) falls back to Cloudflare over
DNS-over-TLS (port 853) when the local servers (192.168.1.1, 192.168.30.53) have no
answer. Here that was reverse (PTR) lookups for 192.168.2.x IoT devices: each one
timed out after 30 s against the blocked 853 and was retried.

Fix: `fallback: false` on the DNS plugin (same as `ha dns options --fallback=false`
in the Terminal app). Undo with `ha dns options --fallback=true`. With external DNS
blocked by the firewall the fallback could never succeed, so nothing is lost.
