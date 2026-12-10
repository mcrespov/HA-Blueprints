# Changelog

Notable changes to the blueprints. Re-import a blueprint in Home Assistant to get its latest
version; the entries marked **Action needed** require you to open your automations afterwards.

## 2026-12-10

### Added
- **Staged blind closing that respects manual changes** (`staged-cover-closing.yaml`).
- **UPS power outage alerts** (`ups-power-alerts.yaml`).
- **Speaker volume by time of day** (`speaker-volume-day-night.yaml`).
- A documentation page per blueprint in `docs/` and an English README.

### Changed
- All blueprints use the current syntax (`triggers`, `actions`, `action:`) and require
  Home Assistant **2024.10** or later.
- **Door open TTS announcer:** no longer announces "open" when the door is closed during the
  cooldown.
- **Door open TTS announcer — Action needed:** the *Speaker* input is now an entity selector
  (Alexa Media Player devices) instead of a target. Open each automation using it and pick the
  speakers again.
- **Door-activated light after sunset:** `mode: restart`, so reopening the door keeps the light on;
  only door and garage door sensors are offered; lights can be chosen as well as switches.
- **Aqara D1 double remote:** the condition input uses the condition selector.

### Fixed
- `source_url` in every blueprint pointed to a repository that does not exist, so
  **Re-import blueprint** did not work.

## 2022-03-20

- First version: door open TTS announcer, door-activated switch after sunset and Aqara D1 double
  remote.
