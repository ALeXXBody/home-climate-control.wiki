# What the app does

Home Climate Control replaces the boiler's own controller with a smarter one.
This page is the complete picture: what it manages, and how each layer
contributes to *warm house, less gas*.

## The control loop (every 60 seconds)

1. Read every room's temperature and its TRVs' targets.
2. Decide which rooms want heat, and how badly (demand).
3. If any room wants heat → boiler **CH on**; otherwise leave it off.
4. Compute the **flow temperature** from the weather-compensation curve.
5. Apply the gas-saving corrections: condensing pull-down, flow cap, PID boost.
6. Send the flow setpoint to the board; the board applies it to the boiler.

Everything below tunes one of those steps.

## 1. Weather compensation

The core: the colder it is outside, the hotter the radiators need to be.

```
flow = room_setpoint + coefficient × (setpoint − outdoor) / (setpoint − design_outdoor) × 20
```

You set the **coefficient** (how steeply flow rises as it gets colder) and the
**design outdoor** temperature (the coldest you design for). The Diagnostics tab
draws the resulting curve and marks where the house is on it right now.

### Outdoor source priority

1. The boiler's own outdoor sensor (fresh reading)
2. An HA sensor or weather entity (configured fallback)
3. The last known boiler reading, if the board stops reporting

A blank outdoor reading never overwrites the last good value.

## 2. Per-room demand

Most boilers heat the *whole house* when *any* thermostat calls. HCC reads each
room separately and aggregates only the rooms that are actually below target, so
rooms that are already warm do not make the boiler fire.

Each room can have several TRVs, its own temperature sensor, humidity sensor and
window sensors. Three heater-control modes exist:

| Mode | What HCC does |
|---|---|
| **Smart TRV** | Writes setpoints to the TRVs, respects their demand, keeps them aligned with the room target |
| **Valve direct** | Drives the valve opening degree directly, for TRVs that expose a position entity and do not run their own loop |
| **Floor** | Underfloor loop entity plus an optional mixer, with its own timing |
| **Manual** | Observe-only: reports state, never writes to the valve |

## 3. Condensing pull-down

A condensing boiler only reaches its high efficiency while the **return** water
stays below the flue-gas dew point (≈54 °C). When the return creeps above that,
HCC lowers the flow setpoint to pull it back down — reclaiming efficiency a fixed
curve throws away.

## 4. Auto flow cap

If the return stays hot for a sustained window (oversized radiators, mild
weather), HCC trims the **maximum** flow temperature downward, slowly and
bounded, and only while the system is healthy. It is part of **Auto-Optimize**.

## 5. Low-load duty cycling

Below the boiler's **minimum modulation** (say 20 %), most boilers short-cycle.
HCC instead pulses the burner in long on/off slices at the required fraction, so
the flame only runs at its efficient minimum.

## 6. CycleGuard

A minimum burn time plus an adaptive rest between starts, so the boiler is never
hammered with rapid on/off cycles. It also reconciles what it commanded against
what the boiler actually reports, and re-asserts CH when they disagree.

## 7. Learned setbacks

Instead of a fixed "away = −4 °C", HCC measures how fast each room recovers and
sizes that room's setback depth so it can be warm again in time. Leaky rooms get
shallow setbacks, fast rooms get deep ones. The depth is capped, and a safety
margin keeps the recovery inside the window.

## 8. Optimal start (pre-heat)

Using the measured recovery rate and the radiator's dead time, HCC starts
heating *before* your comfort time:

```
start early by:  dead_time + temperature deficit / warm_rate
```

so the room is already warm instead of catching up at full power.

## 9. Dead-time estimation

The lag between "boiler fires" and "room temperature starts to move" is measured
per room and fed into optimal start and setback depth.

## 10. Curve auto-tune

Over time the curve coefficient converges on your house: rooms chronically cold
steepen it, rooms overshooting flatten it. Nudges are small, bounded, and backed
off when the curve is railing against its limits.

## 11. Wind trim

On windy days infiltration increases heat loss. HCC offsets the curve's outdoor
input by the wind speed (needs a weather entity that reports `wind_speed`). Off
by default; the trim is capped so a wrong forecast cannot wreck the curve.

## 12. Solar trim

Sun through a window adds real heat. HCC applies a conservative trim from the
sun's position (or your own irradiance/forecast sensor) so a bright afternoon
does not get the same flow as a grey one.

## 13. Window detection

- **Contact sensors** — any open window pauses that room.
- **No contacts?** HCC watches the temperature slope: an abnormal, sustained
  cool-down with heat on is treated as an open window and pauses the room until
  the room recovers.

## 14. Health flags and insulation score

- **Health flags** — "struggling" patience scales with outdoor load, so a cold
  day does not raise false alarms.
- **Insulation score** — a weather-normalised heat-loss label per room, used to
  scale setback depth and to spot a room that loses heat faster than it should.
- **Airflow-blockage watch** — flags a TRV that says "satisfied" while the room
  keeps starving (diagnostic only; it never changes control).

## 15. Balancing and radiator metering

Each room can carry its radiator's rated power in watts. HCC computes a balance
report and can suggest (opt-in: write) a TRV opening-degree cap for oversized
rooms so all rooms warm up at a similar rate.

## 16. Self-learning (shadow mode)

A per-room model learns how the room responds and scores itself against what
actually happened. It runs in **shadow** — it observes and reports, and never
controls — until you explicitly promote it. Every promotion is reversible and
the model can be rolled back.

## 17. Statistics and gas metering

- Daily gas (kWh and cost), heat demand, burner hours and outdoor temperature
  buckets, plus a 30-day trend and bar charts.
- Gas is estimated from modulation, or from flow/return ΔT when modulation is
  missing, with a calibration multiplier you can check against your real meter.
  See [Gas optimization](Gas-optimization).

## 18. Boards, telemetry and firmware

- **One app, one board.** A config entry binds to exactly one HCS board, and no
  other app adopts it automatically.
- **HTTP primary, MQTT secondary.** HCC polls the board's own portal every 60 s
  and keeps MQTT as the fast feed, so a wedged MQTT session cannot blind the
  integration. If no telemetry arrives for 15 minutes it raises a notification
  and re-asserts its subscription.
- **Board page** — the device's own control page mirrored in the sidebar, with
  two-way settings sync.
- **Firmware updates** — the GitHub catalog, a LAN mirror with signature
  verification, push OTA over MQTT *and* pull-based self-update where the board
  fetches `latest.json` and applies a newer signed release itself.
- **Honest version footer** — the panel shows the version that is actually
  running and warns when the files on disk are newer than the loaded code.

## 19. Room cards and the floor plan

Room cards show temperature, target, mode, demand and valve state, plus battery
chips for the hardware in that room:

| Chip | Meaning |
|---|---|
| 🔘 | TRV battery level |
| 🌡 | Room temperature sensor battery level |

The weakest battery in the room wins, and anything at or below 20 % is marked
low. Rooms whose devices report no battery simply show nothing.

The floor plan lays the same rooms out per floor, with the same live data.

## 20. Backups and safety

- Room configuration is backed up on every write, and a restore sanitises the
  backup before applying it, so a corrupt or hand-edited file cannot inject
  unknown configuration.
- A failsafe keeps the house warm when Wi-Fi or MQTT die; see
  [Failsafe and CycleGuard](Failsafe-and-CycleGuard).
- Every control-loop error surfaces in the UI instead of dying in the log.

---

Next: [Installation](Installation) → [Configuration](Configuration) →
[Using the panel](Using-the-panel).
