# Using the panel

After setup, **Home Climate** appears in the Home Assistant sidebar. It is a
full-screen panel with live-updating data.

After any HCC update, **hard-refresh** the browser (Ctrl+Shift+R) to reload the
panel.

## Header

A live **boiler link pill** sits at the top right:

| Colour | Meaning |
|---|---|
| Green | Board online and the OpenTherm link to the boiler is alive |
| Red — *Board offline* | No telemetry: MQTT down, wrong node id, or the board is off |
| Red — *OT not linked* | The board is answering but the OpenTherm bus is not |

### Footer

The footer shows the version that is **running**, plus how long Home Assistant
has been up:

- `v1.37.2 · HA up 240 min`
- **`code not loaded — restart HA`** appears when the files on disk are newer
  than the loaded code. Updates only take effect after a full restart, and this
  badge exists so a file-only update cannot silently leave old code running.

## Tabs

| Tab | What it is for |
|---|---|
| **Home** | Live overview: outdoor, flow, demand, room summary, the floor plan |
| **Rooms** | Room cards, add/edit rooms, calibration |
| **Statistics** | Daily gas, cost, heat demand and outdoor history |
| **Device** | The linked board: its own control page, settings and firmware |
| **Settings** | Integration options and the self-learning controls |
| **Diagnostics** | Setup analyzer, curve, duty cycle, schedule, occupancy, setbacks |
| **Debug** | Only when explicitly enabled: live event feed and TRV state table |

## Home tab

| Display | Source |
|---|---|
| Outdoor temperature | Boiler OT sensor → HA fallback → last good reading |
| Flow temperature | Current flow water temperature |
| Return temperature | Current return temperature (if reported) |
| Boiler modulation | Burner % (0–100) |
| Flame / CH state | Live burner and CH status |
| Gas estimate | Cost and rate from modulation or ΔT |
| Demand | Which rooms are calling for heat |

Below the cards, the same rooms are laid out as a **floor plan** — one band per
floor, each room tile showing temperature, target and state. Room tiles and room
cards carry **battery chips**: 🔘 for the TRV, 🌡 for the temperature sensor.
The weakest battery in the room is shown and anything at or below 20 % is marked
low; rooms with no battery data show nothing.

## Rooms tab

Each room is a compact card (v1.37 design):

- **Left column** — the room's icon (each TRV shows its real product photo,
  manual/valve rooms the valve photo, floor rooms a vector), the room name
  (26 px) with the HEATING pill and the window-open pill beside it when active,
  then a plain info stack: `Humidity`, `Sensor Battery`, `Valve Battery` —
  low batteries flagged red; rows drop out when a room has no such sensor.
- **Centre** — the temperature cluster, centred in the card and built from
  three independent blocks: a fixed `−/+` column, the temperature tile, and a
  fixed Schedule/Calibrate column. The tile shows **real / target** (target in
  the accent colour, editable in place) with **Heat Demand** and **Valve
  Opening** at its bottom edge. Changing a button can never resize the tile or
  vice versa.
- **Right column** — **Mode** (Heat/Off) and **Profile** dropdowns, and the
  rail stack: **Insights** (dropdown), **Edit**, red **Delete** — all four
  buttons identical in size and colour.

**Profiles drive the dial** (v1.37): selecting a profile writes its absolute
temperature into the room's dial; `+/-` then fine-tune from there, and a nudge
off the preset grid drops the profile to none. Schedule- and occupancy-applied
presets do **not** move the dial — the setback model keeps your base setpoint.

**Heating blocks** (v1.38): every room reports why it is not calling for heat
as a stable attribute — `off`, `window`, `manual` (observe-only) or
`no_temperature`. When the reason is not already visible on the card (the
OFF mode and the OPEN pill cover the first two), the room card shows a
"no temperature data" badge: no usable reading and a silent TRV mean the
loop cannot tell whether the room needs heat.

**Insights** (expandable per card): warm rate (°C/h), dead time (min), pre-heat
lead (min), learned setback depth (°C).

**Schedule** (the button in the cluster) opens the room's own time program —
each room can have its own windows and presets (per-room schedules, v1.37);
a room without one follows the house-wide schedule from Settings.

**Add room** sits above the list. Smart rooms require at least one TRV; manual
(observe-only) rooms do not.

## Statistics tab

- Daily gas in kWh and in cost
- Heat demand as an average percentage, with 1-day and 30-day views
- Burner hours and outdoor temperature buckets
- Daily bar charts and a 30-day trend
- Meter comparison (v1.39): with a meter sensor configured in the gas
  options, the tab shows estimated vs metered gas per day and suggests a
  calibration multiplier (median of the ratios, clamped 0.3–3.0). It is
  never applied automatically — the Apply button writes it once
- Degree-day efficiency (v1.38): gas normalised by heating degree days
  (base 15.5 °C) — the weather-honest kWh/°D number as a 30-day summary
  chip, a daily chart and a table column; days warmer than the base show a dash
- Gas-versus-outdoor scatter: the house's heating signature

## Device tab

Everything about the one board this installation is bound to:

- **Binding** — one installation controls exactly one board; no other app adopts
  it automatically
- **Board controls** — a live replica of the board's own web page: CH and DHW,
  flow setpoint, max modulation, weather compensation, failsafe
- **Settings sync** — reads and writes the board's settings (two-way)
- **Firmware** — catalog from GitHub, the LAN mirror, per-device flash progress,
  post-reboot success, "update all outdated", and a **Pull now** button that
  makes an outdated board fetch and install the new firmware itself

## Settings tab

Editable cards, one per concern:

| Card | Controls |
|---|---|
| Board settings | The linked board and its connection details |
| Curve & flow limits | Coefficient, min/max flow, auto-tune |
| Outdoor & wind | Outdoor fallback sensor, wind trim toggle, weather entity, trim cap |
| Low-load behaviour | Boiler minimum modulation %, duty cycling |
| Schedule | Schedule entity, on/off presets |
| Occupancy (phones) | Enable, presence entities, away/home presets |
| Gas metering | Nameplate kW, minimum kW, nomod factor, calibration, price |
| Auto-Optimize | Master gate for everything that writes to the system |
| Preset temperatures | The absolute temperature behind each preset |
| Your boiler | Make/model detection and manual selection |
| Connection-loss failsafe | Device-side failsafe enable, flow, grace period |
| Self-learning | Training dispatch, per-room scorecards, promotion |

Toggles apply immediately; numeric and select fields have a **Save** button.
Every change writes the integration options and reloads the integration — the
same path as editing rooms. The HA integration page
(**Settings → Devices & services → Configure**) exposes the same fields.

## Diagnostics tab

Read-only engineering telemetry, led by the **Setup & suggestions** checklist:
every capability is ticked against the actual hardware and configuration (green
= ready, orange = nice to have, red = misconfigured). Its rules are generic and
run against your own entities — a smart room without a valve-position entity
lists which TRVs report one, missing outdoor data flags the curve, an unset gas
nameplate flags the estimate's accuracy.

Then:

- **Curve advice (v1.39)** — the Curve coefficient card reads out what the
  auto-tuner has learned in plain language: the house's average error and
  what it means, how many adjustments were made, the last action, and a
  fixed-coefficient note when auto-tune is off. Read-only — the tuner
  itself owns every change
- **Heating curve** — 24 h of operating points, coefficient and flow limits, plus
  the boiler's learned maximum
- **Burner cycles** — starts per hour, last reason, patience multiplier
- **Gas** — mode, ΔT, modulation, nameplate, calibration, rate
- **Schedule** — entity, type and state
- **Occupancy** — presence state and last change
- **Wind trim** — entity and current offset
- **Rooms — setbacks & optional sensors** — learned depths, warm rates, dead
  times, humidity and CO₂ sources
- **Training data** — JSONL logger status
- **1-Wire probes** — detected probes and their roles

## Debug tab

Hidden unless enabled. Shows a live event feed of what HCC actually did, and a
per-room TRV state table: control mode, mode, room temperature, effective target,
demand, valve position, temperature source and window flag.

---

Next: [Gas optimization](Gas-optimization) → [Troubleshooting](Troubleshooting).
