# Engineering Portfolio

## Autonomous UAV Search

Ongoing bachelor's thesis project (work in progress) on visual search for downed UAVs and adaptive viewpoint selection, built with ArduPilot SITL, MAVLink, and YOLO-based detection. Covers search mission planning, camera geolocation, temporal multi-frame tracking, and an evaluation pipeline for aerial imagery.

*Source code is kept private while the thesis is in progress and due to confidentiality constraints of the ongoing research.*

## [Motion-Reactive LED Saber](https://github.com/TheNextVision/motion-reactive-led-saber)

ESP32 firmware (C++ / PlatformIO) that processes 6-axis IMU gyroscope and accelerometer data (MPU6500) to drive real-time I2S multi-channel audio mixing from microSD and a 130-pixel addressable LED blade. Structured across both ESP32 cores and multiple FreeRTOS tasks to keep audio DMA, sensor sampling, LED rendering, and the local WebSocket configuration UI responsive in parallel.

## [Embedded Helmet HUD](https://github.com/TheNextVision/embedded-helmet-hud)

Wearable head-up display and ESP32-S3 firmware (C++ / LVGL) for a custom helmet faceplate. Renders the full 240 × 135 TFT HUD interface—including damped-spring head-motion parallax—while also driving RGBW eye lighting and serving a local Wi-Fi configuration web app. The HUD rendering code is shared directly between the microcontroller firmware and an SDL2 desktop simulator.

## [GPS Speedometer](https://github.com/TheNextVision/gps-speedometer)

Standalone ESP8266 GPS speedometer for RC vehicles focused on reliable, validated speed measurement from a 10 Hz u-blox NMEA stream. Every reading is verified against fix validity, satellite count, timestamp pairing, and speed-uncertainty/spike checks before being accepted into the EEPROM record book and streamed to the embedded WebSocket web app. Core measurement and validation logic is decoupled for native C++ host unit tests.
