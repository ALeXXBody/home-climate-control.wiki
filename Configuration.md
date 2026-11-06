# Configuration

## Rooms

Each room is a zone with its own target, schedule state and learned model.

| Field | Meaning |
|---|---|
| **Name** | Display name, also the climate entity name |
| **Temperature sensor** | Where HCC reads the room's temperature (falls back to the TRV's own reading) |
| **Humidity sensor** | Optional; also falls back to the TRV's `current_humidity` |
| **TRV entities** | One or more `climate.*` valves. HCC reads their targets and demand and keeps them aligned |
| **Floor** | Ground / first / … — drives the floor-plan view |
| **Heat control** | `smart`, `valve`, `floor` or `manual` (see below) |
| **Window sensors** | One or more `binary_sensor.*`; any open pauses the room |
| **Radiator power** | Rated watts, used for balancing and heat-demand accounting |

| Heat control | What HCC does |
|---|---|
| **smart** | Commands the TRV setpoints and respects the valve's own demand |
| **valve** | Drives the valve's opening degree directly, ignoring the TRV's internal loop |
| **floor** | Drives underfloor loop/mixer entities with slower timing and no valve writes |
| **manual** | Observe-only — never writes; useful for hand-turned valves |

> A smart room needs at least one TRV. A room with only a temperature sensor can
> still be observed, but it cannot be commanded.

Rooms can be added, edited and removed from the **Rooms** tab, and every write is
backed up. A restore sanitises the backup before applying it, so a corrupt file
cannot inject unknown fields.

## The heating curve

| Setting | Default | Meaning |
|---|---|---|
| **Min flow** | 25 °C | The flow floor |
| **Max flow** | 75 °C | The flow ceiling |
| **Curve coefficient** | 1.2 | How steeply flow rises as outdoor temperature falls |
| **Design outdoor** | — | The coldest outdoor temperature the curve is designed for |

Rule of thumb: on a cold day, rooms slow to warm → raise the coefficient
slightly; rooms overshooting → lower it. **Auto-tune** does this for you.

The Diagnostics tab draws the curve with the last 24 hours of operating points on
it, so you can see where the house actually sits.

## Presets

Profiles are **absolute temperatures**, not offsets — changing one changes it for
every room that uses it:

| Preset | Default |
|---|---|
| **Comfort** | 21 °C |
| **Eco** | 19 °C |
| **Away** | 16 °C |
| **Boost** | 23 °C |
| **none** | no preset applied; the room keeps its own target |

Rooms also have a separate **Mode**: **Heat** or **Off**.

## Schedules and occupancy

- **Heating schedule** — point it at an HA `schedule.*`, `input_select.*` or
  `sensor.*` to drive profiles on a timetable.
- **Occupancy** — phone and person trackers switch rooms to *Away* when everyone
  leaves and back when someone returns.

See [Schedule and occupancy](Schedule) and [Occupancy](Occupancy).

## Auto-Optimize (gas optimizers)

The **Auto-Optimize** master switch lets HCC *write* automatic adjustments. With
it on:

- **Auto-tune curve** — slowly adjusts the coefficient to your house
- **Auto flow cap** — trims the flow ceiling when the return runs hot
- **Auto-balance TRV** (opt-in) — re-balances valve limits per room

With it off, everything stays suggestion-only. The curve auto-tune and flow cap
are on by default; TRV balancing is opt-in.

## Boiler and gas

- **Boiler min modulation** — the lowest continuous fire the boiler can hold,
  which drives duty cycling
- **Rated heat input (kW)** — converts modulation % into gas kWh for statistics
- **Gas price per kWh** — optional, adds cost to the statistics
- **Failsafe** — the flow the board holds on its own if the link dies

See [Gas optimization](Gas-optimization) and
[Failsafe and CycleGuard](Failsafe-and-CycleGuard).

---

Next: [Options and settings](Options-and-settings) →
[Using the panel](Using-the-panel).
