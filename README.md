# Reproductor de audio con ESP32 y ESPHome

Configuraciones de ESPHome para un ESP32 con amplificador I2S MAX98357A.

- `media_player.yaml`: reproductor de red.
- `button_player.yaml`: además reproduce un audio al pulsar un botón en GPIO23.

**Uso:** copia `secrets.example.yaml` como `secrets.yaml`, escribe tus datos y ejecuta `esphome run button_player.yaml`. Los `.yaml` están escritos para la versión de ESPHome de su momento y no se volvieron a compilar.

## English summary

ESPHome configurations for an ESP32 with a MAX98357A I2S amplifier: a network media player and a version that plays a clip when a button is pressed. Copy `secrets.example.yaml` to `secrets.yaml` first.
