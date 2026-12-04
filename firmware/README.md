# LumiChess V1 Firmware

## Current supplied source

**V20 is the current V1 firmware target.** The supplied V20 archive includes the V19 feature line and adds:

- Persistent per-square manual LED color overrides.
- Persistent animation modes, palettes, brightness/speed, and custom slots.
- Configurable sensor-pattern deep sleep with timer-based polling.
- Numeric Home IP access while connected to the home router.

The supplied V19 archive is retained as a historical baseline.

## Source package status

The V19 and V20 ZIP files have been inspected and assembled into a combined LumiChess V1 source package. The full `.ino` sketches, `web_assets.h`, `sensor_ghost_guard.h`, web pages, PC viewer, build script, preview, and validation notes are **not yet committed into this GitHub repository**. This folder is a status note, not the firmware source.

The source package keeps the current V20 project together with the complete V19 snapshot. Do not mix the V19/V20 code with the separate LumiMate V2 NFC-board architecture.

## Arduino build notes from the supplied V20 README

- Board target: ESP32 Dev Module (ESP32-WROOM-32U).
- Required library: FastLED.
- ESP32 core provides WiFi, WebServer, Preferences, HTTPClient, ESPmDNS, Update, and ESP32 sleep APIs.
- Keep the main `.ino`, `web_assets.h`, and `sensor_ghost_guard.h` together in the sketch folder.
- Use an OTA-capable partition scheme for browser firmware uploads.
- Back up saved calibration/settings before changing partition layout or erasing flash.
- Verify/compile before upload; use USB to recover if browser update fails.

## Validation status

The supplied validation notes report browser JavaScript and generated-web-asset checks. They explicitly state that a complete ESP32 Arduino compile, physical flash, real sensor deep-sleep wake, router compatibility, LED current, and sleep current have not been verified on the actual ESP32-WROOM-32U.

Do not describe the firmware as physically validated until those tests are complete.

## Wi-Fi and security

V20 starts the `Smart Chess` AP and optionally joins a home 2.4 GHz router in AP+STA mode. The AP remains available as fallback. The browser updater has no additional web login in the supplied source; keep the board on a trusted network and never forward its web server to the public internet.
