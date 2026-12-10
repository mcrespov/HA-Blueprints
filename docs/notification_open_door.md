# Door open TTS announcer (Alexa)

While a door stays open, repeats a spoken message on your Alexa devices every cooldown period, and says a final message when it is closed.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fnotification_open_door.yaml)

Blueprint file: [`notification_open_door.yaml`](../notification_open_door.yaml)

## Requirements

- Home Assistant 2024.10 or later
- [Alexa Media Player](https://github.com/alandtse/alexa_media_player) (HACS)
- A door `binary_sensor`

## Inputs

| Input | Key | Selector | Default | Description |
|---|---|---|---|---|
| Door Sensor | `door_entity` | entity | required | Entity that causes announcement |
| Speaker | `speaker_target` | entity | required | Alexa device(s) to announce the event on |
| Announcement message | `announcement_message` | text | required | What to say while the door is open |
| Final message | `final_message` | text | required | What to say when the door is closed |
| Announcement cooldown | `cooldown` | number | `10` | The minimum time needed in between announcements |

## How it behaves

1. The door opens.
2. It waits for the cooldown. If the door closes during the wait, it stops at once.
3. If the door is still open, it announces the open message, and repeats from step 2.
4. When the door closes it announces the final message.

## Upgrading from an older version

The *Speaker* input changed from a target selector to an entity selector. Open each automation that uses this blueprint and pick the speakers again.

