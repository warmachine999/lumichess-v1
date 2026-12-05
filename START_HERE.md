# Start Here — LumiChess V1 V20.2

1. Download and extract the V20.2 source package.
2. Open the main .ino file from the package in Arduino IDE.
3. Keep web_assets.h and sensor_ghost_guard.h beside the .ino file.
4. Install the Espressif ESP32 board package and FastLED.
5. Select ESP32 Dev Module and the correct COM port.
6. Press Verify before uploading.
7. Upload over USB first. Keep sensor-pattern deep sleep OFF until the board is calibrated and tested.

## Default connection

- ESP32 hotspot: Smart Chess
- Password: 12345678
- Direct address: http://192.168.4.1/
- Home Wi-Fi is not joined by default. It is an optional Settings action.

## First sensor test

- Remove every chess piece and loose magnet.
- Check the RAW sensor view one square at a time.
- Run the 64-square signature calibration with one test magnet.
- Do not continue if calibration rejects unstable or ambiguous readings.

## Deep sleep

Read docs/RECOVERY_AND_SLEEP.md before enabling sensor-pattern deep sleep. A physical reset/power cycle and USB ROM bootloader remain recovery routes.

## Backups

The V20.2 source ZIP includes the original V19 and V20 ZIP archives, the extracted original sources, and the previous V20.1 patch. Keep a separate copy before making further changes.
