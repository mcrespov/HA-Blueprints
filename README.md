# Blueprints para Home Assistant

Blueprints de automatización para Home Assistant. Requieren la versión 2024.10 o posterior.

## Aviso por Alexa de puerta abierta

Repite un mensaje en los Echo mientras la puerta sigue abierta y dice otro al cerrarla. Necesita la integración Alexa Media Player (HACS).

[![Importar en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fnotification_open_door.yaml)

Fichero: [`notification_open_door.yaml`](notification_open_door.yaml)

## Luz al abrir la puerta de noche

Enciende un interruptor o una luz al abrir la puerta con el sol bajo el horizonte y lo apaga un tiempo después de cerrarla.

[![Importar en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fswitch-on-when-door-opened-after-sunset.yaml)

Fichero: [`switch-on-when-door-opened-after-sunset.yaml`](switch-on-when-door-opened-after-sunset.yaml)

## Mando Aqara D1 doble

Asigna acciones a pulsación simple, doble y larga de cada botón y de los dos a la vez. Para el mando conectado con Xiaomi Gateway 3.

[![Importar en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2FswitchD1-aqara.yaml)

Fichero: [`switchD1-aqara.yaml`](switchD1-aqara.yaml)

## Volumen de los altavoces de día y de noche

Pone un volumen a una hora de la mañana y otro más bajo por la noche, en uno o varios altavoces. Vale para cualquier `media_player`: Echo, Sonos, Google, Chromecast…

[![Importar en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fspeaker-volume-day-night.yaml)

Fichero: [`speaker-volume-day-night.yaml`](speaker-volume-day-night.yaml)

## Avisos de corte de luz con el SAI

Ejecuta las acciones que elijas cuando el SAI pasa a batería, cuando vuelve la luz y cuando la batería del SAI baja del umbral. Pensado para la integración NUT; en las acciones se pueden usar las variables `ups_status` y `battery_level`.

[![Importar en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmcrespov%2FHA-Blueprints%2Fblob%2Fmain%2Fups-power-alerts.yaml)

Fichero: [`ups-power-alerts.yaml`](ups-power-alerts.yaml)

## Instalación manual

En Home Assistant: **Ajustes → Automatizaciones y escenas → Blueprints → Importar blueprint**, y pega la URL del fichero.

## Licencia

MIT
