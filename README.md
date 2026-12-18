# Enphase Battery RBD — Home Assistant Integration

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)

Controls two Enphase IQ Battery settings directly from Home Assistant, through the Enphase Enlighten cloud:

- **Restrict Battery Discharge (RBD)** — the toggle in the Enphase app under Menu → Battery → Restrict battery discharge.
- **Charge From Grid (CFG)** — allows the battery to charge from the grid, so an automation can do it at the cheapest moments.

> **Unofficial.** This integration is not made or endorsed by Enphase. It uses the same web calls as the Enphase web app, which Enphase can change or restrict at any time. Use it at your own risk; see [Security and privacy](#security-and-privacy).

## What it does

Exposes five entities per Enphase site:

| Entity | Type | Description |
|---|---|---|
| `switch.restrict_battery_discharge` | Switch | ON = battery protected (will not discharge), OFF = discharges normally |
| `button.recreate_rbd_schedule` | Button | Recreates the default 24h schedule if it was accidentally deleted |
| `switch.charge_from_grid` | Switch | ON = battery may charge from the grid, OFF = no grid charging |
| `button.recreate_charge_from_grid_schedule` | Button | Creates or replaces the default 24h charge-from-grid schedule |
| `sensor.enlighten_session_status` | Sensor | OK / ERROR — Enlighten cloud session health |

---

## Installation

### HACS (recommended)
1. Add `https://github.com/BartRoels/ha-enphase-battery` as a **custom repository** in HACS (type: Integration)
2. Install **Enphase Battery RBD**
3. Restart Home Assistant

### Manual
Copy the `custom_components/enphase_battery_rbd` folder to your `/config/custom_components/` directory and restart.

---

## Configuration

Go to **Settings → Devices & Services → Add Integration** and search for **"Enphase Battery RBD"**. You will be asked for:

| Field | Description |
|---|---|
| **Enlighten Email** | Your Enphase Enlighten account email |
| **Enlighten Password** | Your Enphase Enlighten account password |
| **Create default 24h RBD schedule automatically** | Recommended — ON by default |

### About the schedule toggle

The RBD master switch only has an effect **when at least one RBD time schedule exists**. With the toggle enabled (default), the integration automatically creates a 00:00–23:59 all-days schedule during setup — so the switch works immediately without needing to open the Enphase app.

If you already have a schedule set up in the Enphase app, you can leave the toggle on (it will replace your existing schedule with an identical all-day one) or turn it off to keep your existing schedule untouched.

If the schedule is ever accidentally deleted from the Enphase app, press the **Recreate RBD Schedule** button entity to restore it instantly.

---

## Charge from grid

`switch.charge_from_grid` works like the RBD switch: one 24h schedule exists permanently and the switch turns it on and off, so an automation can start and stop grid charging at the cheapest moments without creating schedules.

- Turning the switch on creates the default 00:00–23:59 all-days charge-from-grid schedule first if the site has none.
- Use `button.recreate_charge_from_grid_schedule` to create or replace that schedule yourself. It never turns grid charging on.
- While the switch is on, the battery charges from the grid at **any price**. Always gate it with an automation (price, state of charge, grid load).
- Calls used: `POST /schedules/isValid` with `{"scheduleType": "cfg", "forceScheduleOpted": true}`, then `PUT /batterySettings/{battery_id}` with `{"chargeFromGrid": true|false, "acceptedItcDisclaimer": "<time>"}`.

> **Check on your system:** schedules created through the API can show as pending until applied in the Enphase app. If the battery does not charge after turning the switch on, look at the schedule in the app, and enable debug logging for `custom_components.enphase_battery_rbd`.

---

## How it works

The integration replicates the exact authentication flow used by the Enphase battery-profile-ui web app:

1. Logs in to Enlighten with your email and password
2. Obtains a JWT and full session cookie jar (including the session cookie)
3. Refreshes a BP-XSRF-Token via the schedule `isValid` endpoint
4. Calls `PUT /batterySettings/{battery_id}?userId={user_id}&source=enho` with `{"rbdControl": {"enabled": true|false}}` for RBD, or with `{"chargeFromGrid": true|false, ...}` for charge from grid (see above)

> **Key technical insight:** the `batterySettings` endpoint requires a **full Enlighten session** (cookie jar + XSRF token), not just a JWT. A JWT alone returns 403 for homeowner accounts. This integration replicates the complete browser session the Enphase app uses — which is why it works where other approaches fail.

The session is refreshed every 15 minutes automatically. If your Enlighten password changes, HA will show a re-authentication notification so you can update your credentials without reinstalling.

---

## Example automation

Protect the battery while an EV is charging:

```yaml
automation:
  - alias: "Protect battery while EV charges"
    trigger:
      - trigger: state
        entity_id: input_boolean.ev_charging
        to: "on"
    action:
      - action: switch.turn_on
        target:
          entity_id: switch.restrict_battery_discharge

  - alias: "Release battery after EV charging"
    trigger:
      - trigger: state
        entity_id: input_boolean.ev_charging
        to: "off"
    action:
      - action: switch.turn_off
        target:
          entity_id: switch.restrict_battery_discharge
```

---

## Example: charge from grid when electricity is cheap

A simplified example. It has no peak-load guard, so add your own limit if you pay a capacity tariff.

```yaml
automation:
  - alias: "Charge battery from grid when cheap"
    triggers:
      - trigger: numeric_state
        entity_id: sensor.electricity_price      # your price sensor
        below: 0.12
    conditions:
      - condition: numeric_state
        entity_id: sensor.batteries_charge       # your battery % sensor
        below: 90
    actions:
      - action: switch.turn_on
        target:
          entity_id: switch.charge_from_grid

  - alias: "Stop charging from grid"
    triggers:
      - trigger: numeric_state
        entity_id: sensor.electricity_price
        above: 0.12
      - trigger: numeric_state
        entity_id: sensor.batteries_charge
        above: 95
    actions:
      - action: switch.turn_off
        target:
          entity_id: switch.charge_from_grid
```

---

## Troubleshooting

- **The battery does not charge after turning on Charge From Grid:** open the schedule list in the Enphase app. Schedules created through the API can stay *pending* until applied there. Also check that the battery profile allows grid charging.
- **The switch state looks wrong:** the state is read from the schedule list, as for RBD. Enable debug logging for `custom_components.enphase_battery_rbd` and open an issue with the relevant lines.
- **Re-authentication request:** your Enlighten password changed. Enter the new one when Home Assistant asks.
- **Another Enphase integration is installed:** each integration signs in to Enlighten separately. If you see unexpected logouts or 403 errors, try running only one cloud-controlling integration.

---

## Security and privacy

- **Credentials:** your Enlighten email and password are saved in this integration's Home Assistant config entry. Home Assistant does not encrypt these values, so anyone with access to your Home Assistant files or backups can read them. Use a dedicated Enlighten user if you can, and protect your backups.
- **Network:** the integration only talks to `enlighten.enphaseenergy.com` and `battery-profile-ui.enphaseenergy.com` over HTTPS. Nothing is sent to the author or any third party.
- **Logs:** passwords and tokens are never logged. Debug logs show requests and states only; check them before sharing.
- **Cookies:** the session uses a permissive cookie jar (`unsafe=True`) which also accepts cookies from IP-address hosts. Requests only go to the Enphase hosts above.
- **Disclaimer on charge from grid:** turning Charge From Grid on sends `acceptedItcDisclaimer` with the current time, the same field the Enphase app sends when you accept its investment-tax-credit notice. By using this switch you accept that notice on your own account's behalf. Read it in the Enphase app first.
- **Unofficial API:** Enphase can change or block these calls, and using them may not match Enphase's terms of service.

---

## Why not use existing integrations?

| Integration | Approach | Why it fails |
|---|---|---|
| `chinedu40/hacs_enphase_envoy_cloud` | Schedule API (POST) | Schedules land as `pending` — not enforced by hardware without the app's Apply step. Useful for managing schedules alongside this integration. |
| `barneyonline/ha-enphase-energy` | `set_mode` via batterySettings | Missing full cookie jar → 403/500 for most homeowner accounts |
| Local Envoy API (battery mode switch) | `backup` mode | Unreliable — writes don't consistently reach the hardware |

This integration uses the `batterySettings` PUT with full session authentication, which is what worked for RBD without the app's Apply button. For charge from grid, other integrations also exist, for example [mpreissner/ha-enphase-realtime](https://github.com/mpreissner/ha-enphase-realtime) and [foXaCe/enphase-battery](https://github.com/foXaCe/enphase-battery). Charge from grid in this integration is new and has been tested on one system only.

---

## Credits

Authentication flow reverse-engineered from the Enphase battery-profile-ui web app, with foundational research from [chinedu40/hacs_enphase_envoy_cloud](https://github.com/chinedu40/hacs_enphase_envoy_cloud) and [chinedu40/enphase_HA_REST_API](https://github.com/chinedu40/enphase_HA_REST_API).
