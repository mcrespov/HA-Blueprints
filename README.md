# Home Assistant Blueprints

[Leer en español](README.es.md)

Automation blueprints for [Home Assistant](https://www.home-assistant.io/), born from automations
running in real homes. All of them need **Home Assistant 2024.10 or later**.

| Blueprint | What it does | Needs | Import |
|---|---|---|---|
| [Staged blind closing](docs/staged-cover-closing.md) | Lowers blinds in three evening steps, leaving alone any blind lowered by hand. | Position-aware covers | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fstaged-cover-closing.yaml) |
| [UPS power outage alerts](docs/ups-power-alerts.md) | Your actions on power cut, power back and low UPS battery. | NUT or any UPS status sensor | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fups-power-alerts.yaml) |
| [Speaker volume by time of day](docs/speaker-volume-day-night.md) | Day and night volume on any media player. | Any `media_player` | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fspeaker-volume-day-night.yaml) |
| [Door open TTS announcer](docs/notification_open_door.md) | Repeats an Alexa announcement while a door stays open. | Alexa Media Player (HACS) | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fnotification_open_door.yaml) |
| [Door-activated light after sunset](docs/switch-on-when-door-opened-after-sunset.md) | Turns a switch or light on when a door opens at night. | Door `binary_sensor` | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fswitch-on-when-door-opened-after-sunset.yaml) |
| [Aqara D1 double remote](docs/switchD1-aqara.md) | Actions for every press of the Aqara D1 double switch. | Xiaomi Gateway 3 (HACS) | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2FswitchD1-aqara.yaml) |

Each blueprint has its own page in [`docs/`](docs/) with every input, its default and how it behaves.

## Installing

- **One click:** use the *Import* button of the blueprint.
- **Manually:** in Home Assistant go to **Settings → Automations & scenes → Blueprints →
  Import blueprint** and paste the URL of the `.yaml` file.

To update a blueprint later, open its menu in the Blueprints list and choose **Re-import blueprint**.
See the [changelog](CHANGELOG.md) before updating.

## Issues

Found a bug? [Open an issue](https://github.com/mcrespov/HA-Blueprints/issues/new/choose) with your
Home Assistant version and the automation trace.

## License

[MIT](LICENSE)
