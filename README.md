# LumiChess V1

### The original physical smart chessboard

**Magnetic chess pieces · 64 reed switches · 64 RGB LEDs · ESP32-WROOM-32U · local browser dashboard**

![Firmware](https://img.shields.io/badge/Firmware-V20.2-blue)
![Controller](https://img.shields.io/badge/Controller-ESP32--WROOM--32U-informational)
![Sensing](https://img.shields.io/badge/Sensing-64%20reed%20switches-purple)
![Lighting](https://img.shields.io/badge/Lighting-64%20WS2812B-orange)

> Reference images below are from other makers' projects. They are not photographs, PCB artwork, or claims about the physical appearance of LumiChess V1.

![Community reed-sensor chessboard PCB reference](https://pcbwayfile.s3-us-west-2.amazonaws.com/project/21/04/30/0450266186330m.png)

<sub>External reference: a separate community Smart Chess Board project using magnets, reed switches, multiplexers, and an ESP32. [Source project](https://www.pcbway.com/project/shareproject/Smart_Chess_Board.html).</sub>

![External smart chessboard concept render](https://pcbwayfile.s3-us-west-2.amazonaws.com/project/21/04/30/0458245386400.jpg)

<sub>External reference: a separate maker's chessboard render from the same PCBWay project. Not LumiChess hardware. [Source project](https://www.pcbway.com/project/shareproject/Smart_Chess_Board.html).</sub>

---

## Project overview

LumiChess V1 is the first-generation physical chessboard. It reads magnetic pieces through an 8×8 reed-switch matrix, maintains a board state on the ESP32, and provides visual feedback through an addressable RGB LED beneath each square. A local browser interface provides chess controls, lighting tools, settings, and hardware diagnostics.

This repository is intentionally separate from **[LumiMate V2](https://github.com/warmachine999/lumimate-v2)**, the next-generation ESP32-S3, NFC, offline-AI, multi-game platform.

## Current source line

**V20.2 — one-way sensor-signature calibration, hotspot-first Wi-Fi, and safer sensor-pattern deep sleep.**

The supplied V20 was built on the V19 feature line. V20.2 keeps the V20 features and changes the default network policy and sensor-correction method. V19, original V20, and the previous V20.1 source are retained as backups in the V20.2 release package.

The full V20.2 firmware/source package is distributed separately. This GitHub repository contains project documentation and engineering notes; do not mistake the documentation commits for a compiled or hardware-verified firmware release.

## Hardware

| Subsystem | Design |
|---|---|
| Controller | ESP32-WROOM-32U |
| Board | 8 × 8 squares |
| Piece detection | 64 reed switches in an 8-row × 8-column matrix |
| Piece markers | Magnets in chess pieces |
| Lighting | 64 WS2812B RGB LEDs |
| LED data | GPIO 2, GRB order |
| Local control | ESP32-hosted web server |
| Default connection | ESP32 hotspot only |

### Documented pin reference

| Signal | GPIO |
|---|---|
| LED data | 2 |
| Rows R1–R8 | 13, 14, 16, 17, 18, 19, 21, 22 |
| Physical columns C1–C8 | 23, 25, 26, 27, 32, 33, 4, 5 |
| Logical A–H file order in the original mapping | 27, 4, 5, 23, 32, 26, 33, 25 |

Physical column order and logical file order are different. Confirm the saved calibration/mapping before rewiring.

## Wi-Fi: ESP32 hotspot by default

| Setting | Default |
|---|---|
| Network name | Smart Chess |
| Password | 12345678 |
| Direct address | http://192.168.4.1/ |
| Main chess app | http://192.168.4.1/app |
| Hardware console | http://192.168.4.1/dashboard |
| Firmware updater | http://192.168.4.1/update |

The ESP32 does **not** join a saved home router just because credentials exist in flash. To use Home Wi-Fi, open Settings, scan/select a 2.4 GHz network, enter its password, and explicitly press **Connect ESP32 to Wi-Fi**. The opt-in is remembered after that action. The Smart Chess hotspot stays available while Home Wi-Fi is connected. Turn Home Wi-Fi OFF in Settings to return to hotspot-only mode.

The ESP32 has one 2.4 GHz radio. Joining/scanning can briefly affect radio availability. Use the numeric home-network IP shown in Settings rather than relying on mDNS.

## Sensor calibration and one-way cross-triggering

V20.2 no longer applies the old fixed-coordinate G/H suppression table. Instead, one-magnet-at-a-time calibration learns the complete raw physical signature for each logical square.

For a stable directional example:

- Magnet on A produces raw A+B.
- Magnet on B alone produces raw B.

The new learner records that directed relationship. It corrects the interpreted board while leaving raw diagnostic snapshots visible. It only accepts signatures that match the double-read-confirmed scan and repeat identically across three full scans. After all 64 squares, a global row/column solver must find exactly one valid mapping. Ambiguous or incomplete calibration is rejected.

**Important limit:** if a real magnet on B at the same time as A produces exactly the same raw A+B pattern as A's one-way cross-trigger, the input data cannot distinguish those two cases. Previously accepted B occupancy is preserved, but a newly placed B may be suppressed until A is removed. No software can infer information that the sensor matrix does not provide.

A short, bad wire, damaged reed, bridged pad, unstable contact, or changing magnetic interaction still needs physical diagnosis. See [Sensor calibration notes](docs/SENSOR_CALIBRATION.md).

## Sensor-pattern deep sleep

Deep sleep is **OFF by default** and cannot be enabled until a complete, unique 64-square signature calibration is saved. Starting or clearing calibration immediately saves sleep OFF. Once calibration is valid, the user can select marker squares, an ALL/ANY condition, a 1–30 second timer polling interval, and a 3–120 second absent-pattern delay.

When the pattern is absent for the configured delay, the firmware turns off Wi-Fi, the web server, mDNS, and LEDs, then enters ESP32 deep sleep. It wakes on the RTC timer, probes the selected pattern, and either starts the normal application or returns to sleep. This is **timer-polled wake**, not an instant reed-switch edge wake. Home Wi-Fi being connected deliberately keeps the board awake.

A successful sensor wake and a physical reset/power-up both receive a 120-second awake recovery window. Settings also includes **Disable Sensor Deep Sleep Now**, which saves sleep OFF to flash. The ESP32 ROM serial bootloader remains a separate USB recovery path. Read the [Deep Sleep and Recovery guide](docs/RECOVERY_AND_SLEEP.md) before enabling sleep.

## Build and upload

1. Extract the V20.2 source package.
2. Keep the .ino, web_assets.h, and sensor_ghost_guard.h files together in the Arduino sketch folder.
3. Install the Espressif ESP32 Arduino package and FastLED.
4. Select **ESP32 Dev Module**, the correct serial port, and an OTA-capable partition if using browser OTA.
5. Press **Verify** before uploading. The full Arduino ESP32 compilation has not been completed in this environment.
6. Upload over USB first and check Serial Monitor at **115200 baud**.
7. Keep deep sleep disabled until sensor calibration, reset recovery, and USB programming have been confirmed on the actual board.

To rebuild the compressed browser assets after editing files under web:

~~~bash
python tools/build_web_assets.py
~~~

## Verification status

Passed in the source workspace: JavaScript syntax checks, static HTML ID checks, gzip asset byte-for-byte comparisons, and native C++ host tests for directed one-way calibration mapping/correction.

Not yet verified on the physical board: Arduino compilation, USB/OTA flashing, actual sensor readings, physical cross-trigger behavior, Home Wi-Fi router compatibility, LED supply/current, deep-sleep current, and real timer wake timing. See [the validation record](tests/VALIDATION.md).

## Project documents

- [Start here](START_HERE.md)
- [V20.2 change log](CHANGELOG_V20_2.md)
- [V19/V20 source review](docs/V19_V20_REVIEW.md)
- [Sensor calibration](docs/SENSOR_CALIBRATION.md)
- [Network modes](docs/NETWORK_MODE.md)
- [Deep sleep and recovery](docs/RECOVERY_AND_SLEEP.md)
- [Hardware overview](docs/HARDWARE.md)
- [Pinout and logical mapping](docs/PINOUT.md)
- [Test plan](docs/TEST_PLAN.md)
- [Validation record](tests/VALIDATION.md)
- [Image credits](docs/IMAGE_CREDITS.md)

## Version separation

- **LumiChess V1:** ESP32-WROOM-32U, reed switches, magnetic pieces, RGB chessboard.
- **[LumiMate V2](https://github.com/warmachine999/lumimate-v2):** ESP32-S3, custom PCB, NFC piece identification, offline AI, and a multi-game platform.

Keep their firmware, sensing, pin maps, and PCB assumptions separate.
