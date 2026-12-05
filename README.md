<div align="center">

# LumiChess V1

### The original physical smart chessboard

**A connected chessboard that detects magnetic pieces, tracks the physical position, and uses RGB lighting to guide play.**

![ESP32](https://img.shields.io/badge/Controller-ESP32--WROOM--32U-blue)
![Board](https://img.shields.io/badge/Board-8%C3%978-green)
![Sensors](https://img.shields.io/badge/Sensors-64%20Reed%20Switches-purple)
![Lighting](https://img.shields.io/badge/Lighting-64%20WS2812B-orange)

</div>

---

## Current firmware line

<badge color="success">V20.1 calibration guard patch</badge>

The supplied **Chess Web V20** source builds on the V19 feature line. V19 is retained unchanged as the previous snapshot. V20.1 is a small hardening patch to the 64-square one-magnet calibration.

V20 adds persistent per-square LED colors, persistent animation/settings, configurable sensor-pattern deep sleep, and numeric Home IP access. V20.1 requires exactly one raw sensor hit and one double-read-confirmed hit on the same physical intersection across three consecutive scans. Multi-hit or unstable readings are rejected, with the detected physical intersections and GPIO pairs reported.

The V20.1 source package is provided separately; its complete firmware files are not yet committed in this GitHub repository. See [V19 / V20 source review](docs/V19_V20_REVIEW.md) and the [firmware source status](firmware/README.md). It has not been compiled or tested on the physical board.

## Project identity

**LumiChess V1** is the first-generation physical chessboard. It uses magnetic pieces, an 8×8 reed-switch matrix, an ESP32-WROOM-32U, 64 individually addressable RGB LEDs, and a local browser dashboard.

This repository is separate from **[LumiMate V2](https://github.com/warmachine999/lumimate-v2)**, the next-generation NFC and offline-AI smart board.

## V1 hardware

| Subsystem | Design |
|---|---|
| Controller | ESP32-WROOM-32U |
| Board | 8 × 8 squares |
| Piece detection | 64 reed switches, 8-row × 8-column matrix |
| Piece markers | Magnets in the chess pieces |
| Lighting | 64 WS2812B RGB LEDs |
| LED data | GPIO 2, GRB |
| Local AP | `Smart Chess` |
| AP address | `192.168.4.1` |
| Home network | Optional 2.4 GHz router connection |
| Home access | Numeric IP shown in Settings → Wi-Fi |
| Optional mDNS | `smartchess.local` |

## Wi-Fi behavior

The supplied V20 firmware starts the ESP32 hotspot and can also connect to a saved home router in AP+STA mode. **The hotspot remains enabled as a fallback**; home Wi-Fi does not replace it. Hotspot-only mode disables the saved-router auto-reconnect path. The ESP32 has one 2.4 GHz radio, so scanning and joining may briefly affect the hotspot.

If the goal is to stop the ESP32 from broadcasting its own network, the supplied code does not yet implement that behavior.

## Main features

- Physical piece-position detection and board mirroring.
- Chess controls, move feedback, learning, and puzzles.
- 64-square RGB lighting, animations, and Light Lab.
- Saved manual LED overrides and persistent animation/settings in V20.
- Sensor mapping, calibration, raw testing, and diagnostics.
- Touch and programmable spare-GPIO controls.
- Browser firmware updater.
- Configurable sensor-pattern deep sleep with timer-based polling.

During deep sleep, Wi-Fi, the web server, mDNS, and LEDs are unavailable. The ESP32 wakes on a timer to check the selected sensor pattern; it is not an immediate reed-switch GPIO wake.

Feature availability depends on the firmware and connected hardware. A dashboard control alone is not proof of physical validation.

## Hardware and documentation

- [Hardware overview](docs/HARDWARE.md)
- [Pinout and logical matrix mapping](docs/PINOUT.md)
- [Test plan](docs/TEST_PLAN.md)
- [V19 / V20 source review](docs/V19_V20_REVIEW.md)
- [Firmware source status](firmware/README.md)

## Important engineering notes

- Verify the saved row/column mapping before rewiring.
- Test all 64 squares individually, including H8.
- Check adjacent-switch activation and matrix ghosting before calibration.
- Use a regulated LED supply sized for the full LED load and a common ground.
- The browser firmware updater has no additional login in the supplied source. Keep the board on a trusted network and do not expose its web server to the public internet.
- Do not publish home Wi-Fi passwords, API tokens, or other private credentials.
- Compile the exact sketch with the intended ESP32 board profile and OTA-capable partition before flashing.

## Version separation

- **LumiChess V1:** ESP32-WROOM-32U, reed switches, magnetic pieces, RGB chessboard.
- **LumiMate V2:** ESP32-S3, custom PCB, NFC piece identification, offline AI, and multi-game platform.

Keep the pin maps, sensing code, and firmware architecture separate.
