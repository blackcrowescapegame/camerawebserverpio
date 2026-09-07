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
prints the camera web-server URL. If the Wi-Fi connection is interrupted, the
device detects it and retries the connection every five seconds while keeping
the camera server and OTA handler running.

## OTA updates

The first upload after this conversion must be performed over USB so the new
two-slot OTA partition table is written to flash:

```sh
deploylocal
```

After that, upload wirelessly with:

```sh
deployall
```

These commands use `deploylocal.cmd` and `deployall.cmd`. The local command
uploads over `COM4`; the OTA command uploads to `192.168.70.106`.

The OTA environment uses `camerawebserver.local` by default. If mDNS is not
available, use the `esp-wrover-kit-ota` environment directly and provide the
device IP:

```sh
pio run --environment esp-wrover-kit-ota --target upload --upload-port <device-ip>
```

The OTA password is configured in both `src/main.cpp` and `platformio.ini`.

The selected camera is `CAMERA_MODEL_WROVER_KIT`. To use different hardware,
select the corresponding camera model in `src/main.cpp` and update the
PlatformIO `board` setting when necessary.
