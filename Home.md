# Home Climate Control

**Multi-zone heating control for Home Assistant** — weather-compensated,
OpenTherm-native, and gentle on the gas bill.

Home Climate Control is a pair of projects that turn an ordinary gas boiler into
a self-tuning, per-room heating system:

| Piece | What it is |
|---|---|
| **HCC** | A Home Assistant custom integration plus a sidebar app — the brain. It reads every room's demand, computes the lowest boiler flow temperature that still keeps the house warm, and drives the boiler on/off. |
| **HCS** | ESP32/ESP8266 firmware plus a DIY OpenTherm adapter — the hands. It talks to the boiler over OpenTherm and to Home Assistant over MQTT/HTTP. Repo: [ALeXXBody/home-climate-system](https://github.com/ALeXXBody/home-climate-system). |

| | |
|---|---|
| **Integration repo** | [ALeXXBody/home-climate-control](https://github.com/ALeXXBody/home-climate-control) |
| **Current version** | **v1.32.0** |
| **Companion firmware** | [HCS v1.5.32](https://github.com/ALeXXBody/home-climate-system/releases/tag/v1.5.32) |
| **Minimum Home Assistant** | 2026.10 |
| **License** | MIT |

## In 60 seconds

1. **Install the HCC integration** from Home Assistant's built-in **Marketplace**.
2. **Flash the HCS firmware** onto an ESP32/ESP8266 wired to your boiler's
   OpenTherm port.
3. **Add rooms** and point each at its TRV and a room temperature sensor.
4. Done — the controller weather-compensates, condenses, duty-cycles and
   (optionally) auto-tunes the curve for you.

## What it manages

- **Weather-compensated flow temperature** — the outdoor temperature drives a
  heating curve, and the lowest workable curve wins through auto-tune.
- **Per-room demand** — only rooms that are actually below target call for heat,
  each room with its own TRVs, setpoint, schedule state and window sensors.
- **Gas-saving corrections** — condensing pull-down, auto flow cap, low-load duty
  cycling, CycleGuard, wind trim, solar trim and TRV balancing.
- **Learning** — dead-time, warm-up rate, setback depth and an insulation score
  per room. The self-learning model runs in shadow mode and only controls when
  you promote it.
- **Visibility** — a sidebar app with live rooms, a floor plan, daily statistics,
  the board's own control page, diagnostics and a firmware updater.
- **Resilience** — failsafe keep-warm when MQTT/Wi-Fi die, one app bound to
  exactly one board, HTTP telemetry as the primary feed and MQTT as the fast
  secondary, plus signed pull-based firmware updates.

## Pages

| Page | What's in it |
|---|---|
| [What the app does](What-the-app-does) | The full feature set, layer by layer |
| [Installation](Installation) | Marketplace install, firmware, wiring |
| [Quick start](Quick-start) | The first ten minutes after install |
| [Configuration](Configuration) | Rooms, floors, the curve, presets |
| [Options and settings](Options-and-settings) | Every option, what it does, its default |
| [Using the panel](Using-the-panel) | What each tab of the sidebar app shows |
| [Gas optimization](Gas-optimization) | Why this burns less gas, and how gas is metered |
| [Learning and setbacks](Learning-and-setbacks) | Calibration, dead-time, optimal start |
| [Schedule and occupancy](Schedule) | HA schedules, presets, phone presence |
| [Occupancy](Occupancy) | Phone presence and the sticky override |
| [Failsafe and CycleGuard](Failsafe-and-CycleGuard) | Connection-loss protection, short-cycle prevention |
| [Troubleshooting](Troubleshooting) | Known issues and fixes |
| [FAQ](FAQ) | Common questions |

## Requirements

- Home Assistant **2026.10** or newer (the Marketplace needs 2026.11+; manual
  install works on 2026.10)
- MQTT configured in Home Assistant
- A **Home Climate System** board — [hardware and firmware repo](https://github.com/ALeXXBody/home-climate-system)
- An outdoor temperature source: the boiler's own sensor, or an HA sensor or
  weather entity as fallback

A board is not strictly required to look around: the integration ships a
**Demo mode** with simulated rooms.
