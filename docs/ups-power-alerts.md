# UPS power outage alerts

Runs your own actions when the UPS switches to battery (power cut), when mains power comes back, and when the UPS battery drops below a threshold.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fups-power-alerts.yaml)

Blueprint file: [`ups-power-alerts.yaml`](../ups-power-alerts.yaml)

## Requirements

- Home Assistant 2024.10 or later
- A UPS status sensor. With the [Network UPS Tools (NUT)](https://www.home-assistant.io/integrations/nut/) integration this is the *Status* sensor
- A battery charge sensor (`device_class: battery`)

## Inputs

| Input | Key | Selector | Default | Description |
|---|---|---|---|---|
| Status sensor *(UPS)* | `status_sensor` | entity | required | UPS status sensor (in NUT, the "Status" sensor) |
| On-battery state *(UPS)* | `on_battery_state` | text | `On Battery` | Exact state of the status sensor while running on battery |
| Battery charge sensor *(UPS)* | `battery_sensor` | entity | required |  |
| Low battery threshold *(UPS)* | `low_battery` | number | `15` |  |
| When the power goes out *(Actions)* | `on_power_lost` | action | none |  |
| When the power comes back *(Actions)* | `on_power_restored` | action | none |  |
| When the UPS battery is low *(Actions)* | `on_low_battery` | action | none |  |

## How it behaves

- **Power lost** fires when the status sensor changes to the *On-battery state* (`On Battery` by default; check the exact text in **Tools → States** (*Developer tools* before 2026.8)).
- **Power restored** fires when the status leaves that state for anything except `unavailable`/`unknown`, so `Online` and `Online Charging` both count.
- **Low battery** fires when the charge drops below the threshold. A reading right after the sensor comes back from `unavailable` is ignored, so a restart does not trigger it.

Two variables are available in your actions: `ups_status` and `battery_level`.

## Example: Telegram message

In *When the power goes out*, add a **Telegram bot: Send message** action with:

```yaml
action: telegram_bot.send_message
data:
  message: "🔌 Power cut! UPS at {{ battery_level }} %"
```

