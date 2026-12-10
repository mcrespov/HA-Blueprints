# Aqara D1 wireless remote switch (double)

Assigns actions to single, double and long presses of each button of the Aqara D1 double wireless switch, and of both buttons together.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2FswitchD1-aqara.yaml)

Blueprint file: [`switchD1-aqara.yaml`](../switchD1-aqara.yaml)

## Requirements

- Home Assistant 2024.10 or later
- [Xiaomi Gateway 3](https://github.com/AlexxIT/XiaomiGateway3) (HACS) with the D1 paired, exposing an *action* sensor

## Inputs

| Input | Key | Selector | Default | Description |
|---|---|---|---|---|
| Remote | `remote` | entity | required | Action Sensor Aqara |
| Condition | `condition` | condition | none | Condition to test before handling a button press |
| Left Click | `left_click` | action | none |  |
| Left Double | `left_double` | action | none |  |
| Left Long | `left_long` | action | none |  |
| Right Click | `right_click` | action | none |  |
| Right Double | `right_double` | action | none |  |
| Right Long | `right_long` | action | none |  |
| Both Click | `both_click` | action | none |  |
| Both Double | `both_double` | action | none |  |
| Both Long | `both_long` | action | none |  |

## Notes

- The blueprint listens to the `action` attribute of the sensor and reacts to `button_1_*`, `button_2_*` and `button_both_*` values.
- Newer versions of the Xiaomi Gateway 3 integration may expose the remote differently. If presses are not detected, check the sensor in **Tools → States** (*Developer tools* before 2026.8) while pressing a button.

