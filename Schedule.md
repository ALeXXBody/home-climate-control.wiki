# Schedule and occupancy

Connect an HA schedule to drive room presets automatically — or give each room
its own program.

## Per-room schedules (v1.37)

Every room can have its own time program, edited from the room card's
**Schedule** button in the temperature cluster. A room with its own schedule
follows it; a room without one follows the house-wide schedule below. Each
window picks a profile (none/away/eco/comfort/boost) with optional pre-heat,
so the office can be comfort from 08:00 while the bedroom stays eco until
22:00.

## Supported entity types

| Type | How it works |
|---|---|
| `schedule.*` | ON/OFF windows → on-preset / off-preset |
| `input_select.*` | State **is** the preset name (e.g. `eco`, `comfort`, `away`) |
| `sensor.*` | State **is** the preset name (e.g. `comfort`, `night`) |

## Setup

1. Go to **Settings → Devices & services → Home Climate Control → Configure**
2. Set **Heating schedule entity** to your `schedule.*`, `input_select.*`, or `sensor.*`
3. For `schedule.*`: set **Schedule on preset** (default: `comfort`) and **Schedule off preset** (default: `eco`)
4. Click **Submit**

## How each type works

### schedule.* (recommended)

HA's built-in `schedule` entity has time windows that are either ON or OFF:

| Window state | Preset applied |
|---|---|
| ON | `schedule on preset` (default: comfort) |
| OFF | `schedule off preset` (default: eco) |

**Example:** Schedule ON 06:00–22:00 = comfort, OFF 22:00–06:00 = eco.

The schedule preset applies to every smart room that doesn't have an active manual override.

### input_select.* / sensor.*

The entity's current state is treated as a preset name directly:

| State | What happens |
|---|---|
| `comfort` | Applies `comfort` to all smart rooms |
| `eco` | Applies `eco` |
| `away` | Applies `away` |
| `boost` | Applies `boost` |
| `none` / `off` | Clears the preset (rooms keep their own targets) |
| Any other value | Matched against the aliases below (`night` → `eco`, `home` → `comfort`, …) |

This lets you use **any** automation or dashboard button to change presets — just set the input_select/sensor to the preset name.

## Sticky manual override

When the schedule changes preset:
- All smart rooms follow the new preset
- If you **manually** change a room (e.g. switch from comfort to eco via the room card):
  - That manual choice **sticks** until the next schedule change or occupancy transition
  - The schedule does **not** immediately override your manual selection

This means you can temporarily adjust a room without fighting the schedule.

## Interaction with occupancy

| Presence | Schedule | Room gets |
|---|---|---|
| Away | Any | Away preset (occupancy wins) |
| Home | Active window | Schedule's on-preset |
| Home | Inactive window | Schedule's off-preset |
| Home | None configured | Home preset from occupancy |

## Preset aliases

The state text of an `input_select`/`sensor` is matched case-insensitively
against these names:

| State text | Preset applied |
|---|---|
| `none`, `off` | none (room keeps its own target) |
| `away`, `not_home`, `leaving` | away |
| `eco`, `night`, `sleep` | eco |
| `comfort`, `home`, `present`, `on`, `heat` | comfort |
| `boost` | boost |

Anything unrecognised is ignored, so a stray state cannot silently change how the
house heats.

## Tips

- Use `input_select` on your dashboard for manual preset switching that the schedule can override
- Schedule + occupancy is the most common setup: schedule drives daytime, occupancy handles absence
- Check the **Diagnostics** tab to see which schedule is active and what preset is assigned
