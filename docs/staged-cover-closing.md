# Staged blind closing that respects manual changes

Lowers blinds in three steps in the evening: a step relative to sunset, a second one after sunset and a final close at a fixed time. A blind someone has lowered by hand is left alone, and blinds are never raised.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fstaged-cover-closing.yaml)

Blueprint file: [`staged-cover-closing.yaml`](../staged-cover-closing.yaml)

## Requirements

- Home Assistant 2024.10 or later
- Covers that report `current_position` (most Shelly, Zigbee and Z-Wave blind controllers do). Covers without it are skipped

## Inputs

| Input | Key | Selector | Default | Description |
|---|---|---|---|---|
| Blinds | `covers` | entity | required | Covers with position support |
| Respect manual changes | `respect_manual` | boolean | `true` | Only move a blind if it is still at (or above) the position the previous step set. Off: move every blind that is above the step's target. |
| Offset from sunset *(Step 1 - evening)* | `step1_offset` | duration | hours=-1 | Negative means before sunset |
| Position *(Step 1 - evening)* | `step1_position` | number | `60` |  |
| Offset from sunset *(Step 2 - night)* | `step2_offset` | duration | hours=1 minutes=30 |  |
| Position *(Step 2 - night)* | `step2_position` | number | `36` |  |
| Time *(Step 3 - close)* | `step3_time` | time | `23:30:00` |  |
| Position *(Step 3 - close)* | `step3_position` | number | `0` |  |

## How it behaves

Each step only moves a blind whose position is **above** a threshold:

| Step | Default target | Moves a blind if its position is above |
|---|---|---|
| 1 (1 h before sunset) | 60 % | 60 % |
| 2 (1 h 30 after sunset) | 36 % | 59 % (still where step 1 left it) |
| 3 (23:30) | 0 % | 35 % (still where step 2 left it) |

With *Respect manual changes* off, each step moves every blind that is above its own target instead.

## Notes

- The sunset offsets use a duration with negative values allowed: a negative offset means before sunset.
- Keep the targets decreasing from step to step; the blueprint never raises a blind.

