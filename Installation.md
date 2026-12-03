# Installation

Two things get installed: the **HCC integration** in Home Assistant and the
**HCS firmware** on an ESP board.

## Requirements

- Home Assistant **2026.10** or newer (the Marketplace needs 2026.11+)
- The **MQTT** integration in Home Assistant
- A Home Climate System board and a DIYLess (or equivalent) OpenTherm adapter
- An outdoor temperature source: the boiler's own sensor, or an HA sensor or
  weather entity as fallback

## 1. The HCC integration

### Marketplace (recommended)

One-click: [**Open this repository in your Home Assistant Marketplace**](https://my.home-assistant.io/redirect/hacs_repository/?owner=ALeXXBody&repository=home-climate-control&category=integration).

1. **Settings → Marketplace** → search **Home Climate Control** → **Install**
2. **Restart Home Assistant** (Settings → System → Restart)
3. **Settings → Devices & services → + Add integration**
4. Search for **Home Climate Control** and complete the wizard

Not in the catalog yet? Add
`https://github.com/ALeXXBody/home-climate-control` as a custom repository in
Marketplace (category **Integration**), then install from there.

### Manual install

1. Clone or download [the repository](https://github.com/ALeXXBody/home-climate-control)
2. Copy `custom_components/home_climate_control` into your config directory, so
   you end up with `config/custom_components/home_climate_control/`
3. Restart Home Assistant
4. Continue with **Add integration** above

### Setup wizard

**Step 1 — the boiler connection**

| Field | What to enter |
|---|---|
| MQTT topic prefix | Default `hcs` (the board's default) |
| Board node id | e.g. `hcs-aabbccddeeff` — printed on the serial console at boot, or found through MQTT discovery |
| Min flow temperature | Lowest allowed flow setpoint, default 25 °C |
| Max flow temperature | Highest allowed flow setpoint, default 75 °C |
| Heating curve coefficient | Starting slope, default 1.2; auto-tune adjusts it over time |

The wizard discovers the board over MQTT and asks you to confirm the node id.
The entry then binds to **that one board**; a different board is never adopted
automatically.

**Step 2 — rooms (at least one)**

| Field | Required | Notes |
|---|---|---|
| Room name | Yes | e.g. "Living Room" |
| Temperature sensor | Yes | `sensor.*` reporting °C |
| Window/door sensors | No | any open pauses the room |
| TRV climate entities | No for a manual room, yes for a smart one | `climate.*` |
| Floor | No | drives the floor plan |

### Demo mode

Choose **Demo mode** in step 1 instead of a board. It creates a simulated boiler
and two rooms whose temperatures evolve over time — no MQTT, no hardware. Open
the sidebar, set a room to **Heat** and watch demand and flow respond.

## 2. The HCS firmware

### Hardware

An ESP board with a Master OpenTherm shield on the boiler's OpenTherm terminals.
Tested boards: ESP8266 D1 mini, LOLIN C3 mini v2.1 (direct shield fitment),
LOLIN S2 mini, ESP32 D1 mini, ESP32-S3-Zero.

### Flash

- **PlatformIO** — clone
  [ALeXXBody/home-climate-system](https://github.com/ALeXXBody/home-climate-system),
  then `pio run -e <your_board> -t upload`
- **Over the air** — from the panel's Device tab once the board already runs an
  older firmware
- **Browser flasher** — the firmware repo publishes ready-made images

### First boot

1. The board opens a captive portal (`HCS-Setup-XXXX`).
2. Join it and enter your Wi-Fi and MQTT broker details (usually the Mosquitto
   add-on at `192.168.x.x:1883`).
3. Reboot. The board connects to MQTT and announces itself to Home Assistant.

The admin password is derived from the board's MAC address and is printed at
first boot; change it in the board's web UI.

## 3. Wiring notes

- The board is the **OpenTherm master**; the boiler is the slave.
- If the boiler already has its own OpenTherm thermostat, HCS can run in
  **gateway mode** to bridge both — see the hardware repo.
- CH is **off at boot** by design. Nothing heats until Home Assistant tells it to,
  or until the failsafe takes over.

## Updating

**Integration:** Settings → Marketplace → Home Climate Control → **Update**, then
restart Home Assistant and hard-refresh the panel (Ctrl+Shift+R).

**Firmware:** the Device tab lists the catalog, shows what each board runs, and
flashes the update — or the board pulls a newer signed release itself.

## Troubleshooting

See [Troubleshooting](Troubleshooting) if the integration does not appear or the
board cannot connect.
