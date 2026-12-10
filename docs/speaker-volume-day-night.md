# Speaker volume by time of day

Sets a daytime volume in the morning and a lower one at night on one or more speakers.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fspeaker-volume-day-night.yaml)

Blueprint file: [`speaker-volume-day-night.yaml`](../speaker-volume-day-night.yaml)

## Requirements

- Home Assistant 2024.10 or later
- Media players that support `media_player.volume_set` (Echo via Alexa Media Player, Sonos, Google Cast, etc.)

## Inputs

| Input | Key | Selector | Default | Description |
|---|---|---|---|---|
| Speakers | `speakers` | target | required | Media players whose volume will be set |
| Day starts at *(Day)* | `day_time` | time | `09:00:00` |  |
| Day volume *(Day)* | `day_volume` | number | `50` |  |
| Night starts at *(Night)* | `night_time` | time | `00:00:00` |  |
| Night volume *(Night)* | `night_volume` | number | `20` |  |

## Notes

- The speakers input is a target, so you can pick single players, a device or a whole area.
- The volume is only set at the two times. If a speaker is offline at that moment it keeps its previous volume.

