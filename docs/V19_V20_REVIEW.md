# V19 / V20 / V20.2 Source Review

## Source archives

- Previous firmware: Chess_Web_V19_Light_Hub_Fixed.zip
- Supplied newer firmware: Chess_Web_V20_Sensor_Sleep_AutoSave.zip
- V20.1 patch archive: LumiChess_V1_V20_1_Calibration_Guard_Fix.zip
- Current patched working source: V20.2

## V20 feature line

The supplied V20 firmware builds on V19 and adds persistent manual square LED color overrides, persistent animation/settings values, sensor-pattern deep sleep, and numeric Home IP access.

## V20.2 network behavior

- Boot starts the ESP32 AP named Smart Chess.
- Default AP address: 192.168.4.1.
- Saved SSID/password do not cause automatic router joining.
- Home Wi-Fi is enabled only after the user explicitly presses Connect in Settings; the opt-in is saved in Preferences.
- While Home Wi-Fi is active, the ESP32 AP remains available.
- The user can switch Home Wi-Fi off and return to hotspot-only mode.
- Home Wi-Fi being connected deliberately prevents sensor-pattern deep sleep.

This is not Home-Wi-Fi-only mode. It is hotspot-only by default, with an optional user-enabled Home Wi-Fi connection.

## Why the sensor logic changed

The earlier firmware included a fixed, directional ghost-suppression table with assumptions such as G8→G7, H8→H7, G2→H2, H3→G3, plus additional row/fanout rules. These fixed rules can suppress the wrong squares on a board whose actual wiring behavior differs.

The raw matrix input is taken from the ESP32's row/column GPIO reads. The fixed guard only changes the corrected logical view; it does not create a raw electrical HIGH reading. Therefore V20.2 does not apply that old coordinate table.

## V20.2 one-way signature calibration

- The user is prompted through A1–H8, one test magnet at a time.
- All other pieces/magnets must be removed.
- Each prompted square records the complete raw physical signature, not just one active sensor.
- The raw first-read signature must equal the double-read-confirmed signature.
- It must repeat unchanged across three complete scans.
- Up to 16 stable physical intersections are accepted in a single prompted signature; larger or unstable patterns are rejected.
- After all 64 prompts, the firmware solves one global row/column mapping.
- Zero or multiple valid mappings are rejected; the old mapping is not replaced by a guess.
- The one-way extra targets are learned from the calibration signatures and used only in the interpreted map; raw diagnostic snapshots remain available.
- Calibration scans do not update the live chess position.

### Important unavoidable ambiguity

If a magnet on A produces exactly the same raw A+B input as placing magnets on A and B simultaneously, those cases are indistinguishable to the software. An already accepted B is preserved, but a newly introduced B may be suppressed until A is removed. A stable learned correction cannot repair a short, broken reed, bad connector, bridged pad, unstable contact, or arbitrary matrix ghosting.

## V20.2 sensor-pattern deep sleep

- Off by default.
- Select one or more logical squares.
- Select ALL or ANY.
- Timer poll interval: 1–30 seconds.
- Absent-pattern idle delay: 3–120 seconds.
- Wi-Fi AP/STA, web server, mDNS, and LEDs are disabled while asleep.
- A timer wake probes the matrix and either starts the full application or returns to sleep.
- This is timer polling, not immediate reed-switch edge wake.
- Home Wi-Fi connected mode prevents sleep.
- Learned phantom-target squares are rejected as sleep markers.
- Older saved patterns overlapping newly learned phantom targets are disabled at boot.
- Successful marker wake and physical reset/power-up give a 120-second awake recovery window.
- Settings exposes a persistent immediate OFF command for sensor-pattern sleep.

ESP32 deep-sleep wake restarts the application. RAM-only state is lost; settings persisted in Preferences remain. USB recovery is independent of the application; see Espressif's [Boot Mode Selection guide](https://docs.espressif.com/projects/esptool/en/latest/esp32/advanced-topics/boot-mode-selection.html).

## Hardware baseline

- ESP32-WROOM-32U.
- 64 reed switches in an 8×8 matrix.
- 64 WS2812B LEDs, GPIO 2, GRB.
- Rows: 13, 14, 16, 17, 18, 19, 21, 22.
- Physical columns: 23, 25, 26, 27, 32, 33, 4, 5.
- Original logical A–H column order: 27, 4, 5, 23, 32, 26, 33, 25.

Always distinguish physical C1–C8 ordering from logical A–H ordering.

## Validation limits

Passed in the source workspace:
- inline JavaScript syntax checks for five web pages;
- static HTML ID uniqueness checks;
- byte-for-byte gzip asset comparisons;
- host C++ tests for the directed calibration mapping solver and one-way correction filter;
- source checks for AP-only default, Home Wi-Fi opt-in, sleep OFF default, persistent sleep OFF endpoint, and recovery grace.

Not yet tested:
- full Arduino ESP32 compilation;
- USB or browser OTA flashing;
- physical 64-switch readings and calibration;
- actual Home Wi-Fi/router compatibility;
- real current consumption, deep-sleep current, or timer wake timing.

The current package must pass Arduino IDE Verify and physical tests before being called hardware-verified.

## Network security

The browser firmware updater does not implement a separate login. Keep the board on a trusted local network and never expose the HTTP server to the public internet. Do not commit Home Wi-Fi credentials to GitHub.

## Repository/source status

The GitHub repo holds project documentation and engineering notes. The full V20.2 source package is currently supplied separately as a ZIP and is not committed file-by-file in this repository.
