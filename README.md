# ESP32 Camera Web Server

PlatformIO version of the ESP32 CameraWebServer sketch, configured for the
ESP-WROVER-KIT camera board.

## Build and upload

1. Install [PlatformIO](https://platformio.org/), or open this folder with the
   PlatformIO IDE extension.
2. Update the Wi-Fi credentials in `src/main.cpp` if needed.
3. Build and upload:

   ```sh
   pio run
   pio run --target upload
   pio device monitor
   ```

The serial monitor runs at 115200 baud. After connecting to Wi-Fi, the device
prints the camera web-server URL.

The selected camera is `CAMERA_MODEL_WROVER_KIT`. To use different hardware,
select the corresponding camera model in `src/main.cpp` and update the
PlatformIO `board` setting when necessary.
