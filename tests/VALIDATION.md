# LumiChess V1 V20.2 — Validation Record

Date: 2026-12-05

## Passed in the source workspace

- [x] Regenerated all five gzip-compressed browser pages from their HTML sources.
- [x] Node parsed the inline JavaScript in all five pages without syntax errors.
- [x] Static HTML ID check found no duplicate literal IDs in the five pages (script-generated dynamic IDs are not counted).
- [x] Extracted every compressed byte array from web_assets.h, decompressed it, and compared it byte-for-byte with its matching web/*.html file.
- [x] Native C++ host test extracted the current calibration mapping solver and passed directed one-way A→A+B, permuted rows/columns, mirrored file order, missing-primary rejection, and incomplete-calibration rejection.
- [x] Native C++ host test extracted the current learned correction function and passed A→B suppression, preserving an already accepted B, B-only behavior, and correction-disabled behavior.
- [x] Source review confirms AP-only boot default; saved Wi-Fi credentials alone do not auto-join a router.
- [x] Source review confirms the Settings Connect action is the explicit opt-in that enables Home Wi-Fi.
- [x] Source review confirms sensor sleep is disabled by default and the Disable Sensor Deep Sleep Now endpoint saves OFF.
- [x] Source review confirms physical reset/power-up and successful marker wake receive a 120-second awake recovery grace period.
- [x] Source review confirms Wi-Fi is disabled before deep sleep and an RTC timer wake is configured.

## What the host tests prove — and what they do not

The directed sensor tests use synthetic arrays, not the user's physical board. They prove the extracted C++ mapping and correction functions behave as expected for the tested input patterns. They do **not** prove that the real ESP32 GPIO scan receives those exact patterns from the assembled reed-switch matrix.

The browser checks parse JavaScript and verify generated compressed assets. They do not emulate an ESP32, perform a real Wi-Fi connection, or verify physical LEDs and sensors.

## Not tested on the user's hardware

- [ ] Full Arduino ESP32 compilation with the exact installed core and library versions.
- [ ] USB upload to the ESP32-WROOM-32U.
- [ ] Browser OTA upload and recovery.
- [ ] Actual 64-square matrix readings, including the reported asymmetric A→A+B behavior.
- [ ] Physical one-magnet-at-a-time calibration across all 64 squares.
- [ ] Home Wi-Fi opt-in, router compatibility, and numeric LAN IP reachability.
- [ ] Actual LED current, deep-sleep current, and board temperature.
- [ ] Actual timer polling interval and sensor-marker wake behavior.
- [ ] BOOT/EN ROM serial bootloader recovery on the user's specific development board.

## Release gate before flashing

1. Open the V20.2 .ino in Arduino IDE with web_assets.h and sensor_ghost_guard.h in the same sketch folder.
2. Select the ESP32 Dev Module profile and the correct COM port.
3. Install the ESP32 board package and FastLED.
4. Press **Verify**. Resolve every compile error before upload.
5. Upload by USB with sensor deep sleep still disabled.
6. Open Serial Monitor at 115200 baud and confirm the ESP32 hotspot starts.
7. Test individual sensor readings, then run the 64-square signature calibration with exactly one test magnet on the board at a time.
8. Only after the sensor calibration and manual reset/USB recovery pass should sensor-pattern deep sleep be enabled.

A failed or ambiguous calibration is a stop condition, not a prompt to bypass the guard.
