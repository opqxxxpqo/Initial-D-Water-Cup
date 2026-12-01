# Initial D Water Cup

[简体中文](README.md) · **English**

Inspired by the moving water cup in *Initial D*. After securing the device and calibrating it to its current orientation, the water responds to motion by sloshing, bouncing back, or spilling. The interactive cup makes the feel of driving control visible in a playful way; it is not a driving safety measurement tool.

The project includes firmware for an ESP32-S3 round display and an Android APK. Both versions share the same approach to water-surface physics, with platform-specific rendering and motion input. Their visuals are currently not pixel-identical.

## Demo

![Live demonstration of the interactive water cup](demo/water-cup-demo-preview.gif)

The preview above shows the interaction on a physical device. Watch the [full demo video](demo/water-cup-demo.mp4) (approximately 22 seconds, no audio).

| Version | Source code | Test build | Input |
| --- | --- | --- | --- |
| ESP32-S3 round display | [`esp32/`](esp32/) | [`release/Initial-D-Water-Cup-ESP32-test.bin`](release/Initial-D-Water-Cup-ESP32-test.bin) | QMI8658 six-axis IMU, CST816S touch |
| Android | [`android-app/`](android-app/) | [`release/Initial-D-Water-Cup-Android-debug.apk`](release/Initial-D-Water-Cup-Android-debug.apk) | Phone accelerometer and gyroscope; mouse input for web debugging |

Both versions retain 24 water-surface nodes, a fixed physics time step of 120 Hz, a restoration coefficient of 30, damping of 6, a propagation coefficient of 40, and an initial water level of 0.75. The Android version is built with React + Capacitor; it is **not a Godot project**.

## ESP32

Target board: Waveshare ESP32-S3-Touch-LCD-1.28 **touchscreen version**, with a GC9A01A 240 × 240 display, CST816S, QMI8658, 16 MB Flash, and 2 MB PSRAM. `esp32/` is a standalone PlatformIO project that does not require Launcher or any other local project.

```powershell
cd esp32
./scripts/build.ps1 -Action build
```

On Windows, the script temporarily maps the `P:` drive to accommodate working paths containing Chinese characters. Check the serial port before flashing: `esp32/platformio.ini` currently specifies `COM3`. Use `./scripts/build.ps1 -Action upload` to flash the application-related partitions without performing a full-chip erase. Press and hold the water cup for about one second to open the refill, orientation reset, and sensitivity menu.

The ESP32 main program in this repository was copied from the earlier standalone `ESP/water-cup` project. The rendering of the trailing edge of droplets, the IMU response to backward tilt, and the menu hints incorporate subsequent water-cup-specific updates from Launcher, but do not include Launcher, heartbeat, or BLE modules. The new directory has been **successfully built as a standalone project**. Earlier versions received real-device feedback on display and IMU interaction; the BIN exported from this repository has not yet been reflashed onto a physical device. The successful build should therefore not be treated as real-device validation of this version.

## Android

Requires Node.js, JDK 17, and the Android SDK. The APK package name is `com.initiald.watercup`, so it does not overwrite the previous Don't Spill app.

```powershell
cd android-app
npm ci
npm test
npm run build
npx cap sync android
cd android
./gradlew.bat :app:assembleDebug
```

The build output is `android-app/android/app/build/outputs/apk/debug/app-debug.apk`. The APK provided in this repository is a **debug-signed test build** with a minimum Android API level of 22. A production release must be signed by the maintainer using their own release key. The Android build, APK package name, and signature have been checked; installation under the new package name, sensor orientation, and performance still await physical-device validation.

`npm audit --omit=dev` reported zero vulnerabilities in the APK's runtime dependencies. The Capacitor 6 build toolchain still has development-dependency warnings; no forced major-version upgrade that would break compatibility has been performed.

## Code Origins and Acknowledgements

This directory was copied and separated from `dont-spill/` and `ESP/water-cup/` in the original workspace; the original projects were not modified. The ESP32 files `DEV_Config.*`, `LCD_1in28.*`, and `Debug.h` contain Waveshare driver code. Their original copyright and licensing notices must be preserved. Other dependencies are installed according to `package-lock.json` and the PlatformIO configuration.

The project name is used solely as the title of a fan-made creation and does not imply affiliation with the rights holders of *Initial D*. Use only images, audio, and trademark assets that you have created yourself or have permission to use.

## Validation Status

- ESP32: PlatformIO compilation and linking succeeded, and a BIN was generated. The firmware from the new directory has not yet been reflashed on a physical device.
- Android: 10 water-surface physics tests, the TypeScript/Vite build, and the Gradle debug APK build passed. The APK package name and v1/v2 signatures were verified; phone testing is still pending.
- The original Launcher, heartbeat, hardware self-test, and earlier water-cup projects remain unchanged.

The project's original code is licensed under the [MIT License](LICENSE). For third-party code and assets, see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
