# GPS–IMU Dead Reckoning

IoT Lab project 9: a node that positions by GPS while GPS is trustworthy, and
dead-reckons from the last valid fix with an IMU when it is not.

## Hardware

| Part | Interface | Datasheet |
|---|---|---|
| ESP32-WROOM-32 | onboard | [datasheet](docs/datasheets/esp32-wroom-32_datasheet_en.pdf) |
| u-blox NEO-6M | UART, NMEA | [datasheet](docs/datasheets/NEO-6_DataSheet_(GPS.G6-HW-09005).pdf) |
| InvenSense MPU-6050 | I2C | [datasheet](docs/datasheets/MPU_6050.pdf) |

## Docs

- `docs/roadmap.html`: the plan
- `docs/hardware-requirements.html`: equipment list