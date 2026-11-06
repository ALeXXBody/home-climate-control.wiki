# Gas optimization — how (and why) this burns less gas

A plain weather-compensation controller picks a flow temperature from the
outdoor temperature and leaves it there. HCC adds layers that exist only to
spend less gas.

## Condensing (the biggest lever)

A condensing boiler only reaches its ~90 %+ efficiency while the **return** water
is below the dew point (≈54 °C). Above that it behaves like a non-condensing
boiler (~80 %). HCC watches the return temperature and, when it climbs above
54 °C, **drops the flow setpoint** to pull the return back into condensing range.
That is a continuous efficiency reclaim a fixed curve never does.

> Requires the board to publish a return temperature. If yours doesn't report
> one, assign a 1-Wire probe the `return` role and HCC fills the gap. Without
> either, HCC warns once in the log and skips the trim.

## Auto flow cap

If the return keeps running hot (oversized radiators, mild weather), HCC trims
the **maximum flow** downward so the system stops pushing more heat than the
radiators can reject. The walk is slow, bounded, and only runs while the system
is healthy.

## Duty cycling at low load

When demand is below the boiler's minimum modulation, a naive controller either
short-cycles (on/off every minute — inefficient and wearing) or runs flat out at
minimum fire (overheating). HCC pulses the burner in long on/off slices so the
flame only ever runs at its efficient minimum.

## CycleGuard

Minimum burn time (~4 min) plus an adaptive rest between starts. Fewer, longer
burns are more efficient and wear less than many short ones.

## Smart setbacks and optimal start

- **Setbacks** are sized to each room's *actual* recovery speed, so fast rooms can
  drop further without paying a catch-up burn in the morning.
- **Optimal start** begins warming early enough that rooms reach comfort time
  without a full-power blast.

## Curve auto-tune

The weather-compensation curve converges on your house: rooms chronically cold
steepen it, rooms overshooting flatten it. Flow stays as low as possible while
still meeting demand — the definition of using less gas.

## Wind and solar trim

Both correct the curve for what the house is actually losing or gaining:

- **Wind trim** raises the effective heat loss on windy days (needs
  `wind_speed` from a weather entity).
- **Solar trim** credits real solar gain so a bright afternoon gets less flow
  than a grey one.

Both are bounded so a bad forecast cannot wreck the curve.

## Auto-Optimize

The master gate for the optimizers that *write* to the system: curve auto-tune,
the flow cap, and the TRV balance cap. It is on by default in current releases.

- **OFF** — everything stays suggestion-only; the Rooms page still shows what HCC
  *would* change.
- **ON** — the optimizers may apply their changes, each within its own limits,
  with health guardrails and a cooldown.

## TRV balancing

Oversized radiators steal flow from the rest of the house. HCC measures how each
room responds, then suggests an opening-degree cap for the offending TRV — and,
if you allow it, writes that cap to the valve.

## See it working

The **Statistics** tab plots daily gas, heat demand, burner hours and outdoor
temperature, with a 30-day trend and a gas-versus-outdoor scatter that shows your
heating "signature". After a few days you can watch the trend slope down as the
optimizers settle in. The **Diagnostics** tab shows the live working: curve
position, condensing state, duty fraction, cap and balance verdicts.

---

# Gas metering

HCC estimates gas consumption without a physical gas meter. Three modes are
available depending on what the boiler reports.

## Estimation modes

### Modulation (default)

When the boiler reports modulation %:

```
gas = mod% × nameplate_kW × nomod_factor
```

- **mod%** — burner modulation from OpenTherm (MsgID 17)
- **nameplate_kW** — the boiler's rated heat **input**
- **nomod_factor** — multiplier used when mod = 0 but the flame is on (default 0.7)

Most accurate when the boiler has a good modulation readout.

### ΔT estimate

When modulation reads 0 but the flame is active:

```
gas = P_max × ΔT / 20K / η
```

- **P_max** — nameplate input kW
- **ΔT** — flow minus return temperature
- **20K** — reference rise at the design point
- **η** — assumed efficiency (typically 0.9 for condensing)

Uses the real temperature rise in the water as a proxy for gas. Works when flow
and return are both known.

### Hydronic kW

When flow rate is available:

```
kW = flow_rate × (flow − return) × constant
```

## Configuration

**Configure → Gas metering:**

| Option | Default | Description |
|---|---|---|
| Gas nameplate input kW | 0 | Rated **input** kW — not output |
| Gas min input kW | 0 | Minimum modulation in kW (improves low-load accuracy) |
| Gas nomod factor | 0.7 | Fallback when mod = 0 but the flame is on |
| Gas calibration | 1.0 | Multiplier, calibrated against your real meter |
| Gas price | 0 | Price per unit for the cost display |
| Gas meter name | — | Entity name |

### Finding the nameplate kW

Look at the boiler's data plate for "Heat input" or "Gas input" in kW — **not**
"Heat output" or "Net output". Example: a Vaillant ecoTEC Plus 832 is 31.2 kW
input / 29.3 kW output, so you enter 31.2.

### Calibrating

1. Note HCC's reading.
2. Compare with your real gas meter over a known period.
3. Adjust the calibration multiplier — reads high, lower it (0.85); reads low,
   raise it (1.15).
4. Recheck after a week.

## Display

The **Home** tab shows the current estimate. The **Statistics** tab keeps the
daily and 30-day history. The **Diagnostics** tab shows the active estimation
mode, ΔT, modulation, nameplate, calibration and the current gas rate.

---

Next: [Troubleshooting](Troubleshooting).
