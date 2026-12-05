# LumiChess V1 Firmware

## Current source package

**V20.2** is the current patched source package, based on the supplied V20 firmware. V19 is retained unchanged as the previous snapshot. The package also preserves the original V20 and V20.1 source in its Backups folder.

### V20.2 changes

- ESP32 hotspot is the default; Home Wi-Fi is opt-in from Settings.
- Saved credentials alone do not enable automatic router joining.
- Old fixed-coordinate ghost-suppression rules are not applied.
- One-magnet-at-a-time calibration records stable multi-intersection raw signatures, including directional A→A+B patterns.
- Calibration requires exact double-read confirmation and three identical scans.
- Mapping is accepted only when one unique complete row/column solution exists.
- Sensor-pattern deep sleep stays disabled by default and includes a persistent Disable command and a 120-second reset/wake recovery window.
- A selected sleep marker that is a learned phantom target is rejected.
- Starting or clearing calibration immediately saves sensor sleep OFF. Sleep cannot be re-armed until the new 64-square map is uniquely solved.

## Source package layout

The V20.2 package contains the main .ino, generated web_assets.h, sensor_ghost_guard.h, source HTML pages, the asset builder, optional PC viewer, tests, docs, and backups of the original V19/V20/V20.1 materials.

The GitHub repository currently contains documentation and engineering notes. The complete source package is supplied as a ZIP; it has not yet been committed file-by-file into this repository.

## Arduino setup

- Board target: ESP32 Dev Module (ESP32-WROOM-32U).
- Required third-party library: FastLED.
- ESP32 core provides WiFi, WebServer, Preferences, HTTPClient, ESPmDNS, Update, and sleep APIs.
- Keep .ino, web_assets.h, and sensor_ghost_guard.h together.
- Select an OTA-capable partition only if using /update.
- Run Arduino IDE **Verify** before upload.
- First upload should be over USB with sensor deep sleep disabled.
- Serial Monitor: 115200 baud.

## Recovery

Deep sleep removes Wi-Fi and the web server while asleep. A timer wake with no marker match returns to sleep. A physical reset/power-up and successful marker wake give a 120-second awake recovery window. Use the Settings command **Disable Sensor Deep Sleep Now** to save sleep OFF.

The ESP32 ROM serial bootloader is independent of the sketch. On a typical board, hold BOOT (GPIO0) while resetting with EN, then upload over USB. GPIO2 must be floating or low for ESP32 serial download mode; LumiChess uses GPIO2 for LED data, so check attached circuitry if bootloader mode does not start. See Espressif's official [Boot Mode Selection guide](https://docs.espressif.com/projects/esptool/en/latest/esp32/advanced-topics/boot-mode-selection.html).

## Validation

The JavaScript, static IDs, compressed web assets, and extracted C++ host tests passed. Full Arduino compilation and physical board tests have **not** been completed. See tests/VALIDATION.md and docs/RECOVERY_AND_SLEEP.md.

Do not describe the board as verified until the source has compiled and the real board has passed the hardware test plan.
