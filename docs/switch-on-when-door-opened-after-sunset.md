# Door sensor-activated switch after sunset

Turns on a switch or light when a door opens while the sun is below the horizon, and turns it off a while after the door closes.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fswitch-on-when-door-opened-after-sunset.yaml)

Blueprint file: [`switch-on-when-door-opened-after-sunset.yaml`](../switch-on-when-door-opened-after-sunset.yaml)

## Requirements

- Home Assistant 2024.10 or later
- A door or garage door `binary_sensor`

## Inputs

| Input | Key | Selector | Default | Description |
|---|---|---|---|---|
| Door Sensor | `doorsensor_entity` | entity | required |  |
| Switch or light | `light_target` | target | required |  |
| Wait time | `door_closed_wait` | number | `120` | Time to leave the switch on after door is closed |

## How it behaves

- Opening the door again while the light is on restarts the run, so the light stays on.
- If the door is already closed when the wait starts, it goes straight to the off delay.

