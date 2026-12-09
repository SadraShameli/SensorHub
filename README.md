# SensorHub

Firmware for ESP32 devices that monitor climate and noise. It reads temperature, humidity, pressure and gas resistance from a BME680, estimates altitude from pressure, and measures loudness with an I²S microphone.

A unit can send periodic readings over Wi-Fi to a compatible backend. In recording mode, the firmware captures short WAV clips when loudness crosses a configured threshold and sends them to the backend. An OLED display shows readings and setup status.

## Build and flash

Use PlatformIO Core with an ESP32 development board and a USB connection. The firmware uses the I²C wiring in `src/Display.cpp` for the BME680 and SSD1306, and the I²S wiring in `src/Mic.cpp` for the microphone.

From the repository root:

```sh
pio run -e release
pio run -e release -t upload
pio device monitor -e release
```

On an unconfigured unit, join its setup access point and open the address shown on the display. Enter the Wi-Fi and compatible backend settings in the setup page. The unit stores its settings locally. The firmware does not use environment variables for device setup.

The `debug` environment builds diagnostic firmware. Run `pio test -e native` to run the host-side tests with a compiler that supports the configured C++26 mode.

## Layout

- `src/` and `include/` contain the firmware and hardware definitions.
- `lib/` contains sensor drivers and shared code used by the firmware and host tests.
- `test/` contains host tests. `Assets/` includes device enclosure designs.

## Status

This is hardware-specific firmware. Flashing and end-to-end operation require the matching hardware and a compatible backend.

The firmware includes adaptations of the [BME680 driver by Gunar Schorcht](https://github.com/gschorcht/bme680-esp-idf) and the [SSD1306 driver from Espressif](https://github.com/espressif/esp-iot-solution/tree/release/v1.0/components/i2c_devices/others/ssd1306).

## Licence

Proprietary. All rights reserved. No licence is granted; see [LICENSE](LICENSE).
