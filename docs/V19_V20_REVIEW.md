# V19 / V20 Source Review

## Source files reviewed

- V19 archive: `Chess_Web_V19_Light_Hub_Fixed.zip`
- V20 archive: `Chess_Web_V20_Sensor_Sleep_AutoSave.zip`

**V20 is the current V1 source target.** It includes the V19 feature line and adds persistent manual square LED overrides, persistent animation/settings values, configurable sensor-pattern deep sleep, and a direct numeric Home IP link. V19 is preserved as the previous snapshot.

## V20 Wi-Fi behavior

The supplied V20 code starts the ESP32 access point named `Smart Chess`. It can then connect to a saved 2.4 GHz home router using AP+STA mode. The access point is kept as a fallback; joining the home router does not turn it off.

- AP address: `192.168.4.1`
- Home-network access: use the numeric IP shown in Settings → Wi-Fi.
- mDNS name: `smartchess.local` when supported by the client/network.
- Hotspot-only mode disables the saved-router auto-reconnect path.
- The ESP32 has one 2.4 GHz radio. Scanning and joining can briefly affect the hotspot. Automatic reconnect waits for the hotspot to have no clients, while a manual connection can take priority.

Therefore, this build adds home-router access but does **not** eliminate the ESP32 hotspot. If the goal is to stop the ESP32 from broadcasting its own access point, a separate Wi-Fi behavior change is required.

## V20 sensor-pattern deep sleep

The firmware allows a comma-separated selection of squares from A1 to H8 and an ALL or ANY match rule. The timer probe interval is configurable from 1 to 30 seconds; the idle delay is configurable from 3 to 120 seconds.

When the configured pattern is absent for the idle delay, the ESP32 enters deep sleep. During sleep, Wi-Fi, the web server, mDNS, and LEDs are unavailable. The device wakes on a timer, scans the matrix, and restores the normal application when the configured pattern matches. This is timer-based polling, not immediate GPIO wake on a reed-switch edge.

Calibration, manual reed testing, single-magnet test, arcade games, active physical lift/move guidance, and OTA activity are excluded from sleep entry.

## Other V20 changes

- Manual per-square LED color overrides are stored in Preferences and restored after boot.
- Animation mode/palette, brightness/speed, game and move-guide colors, and custom animation slots are persisted.
- Global HARD SAVE includes sensor-pattern sleep settings.
- The browser firmware uploader remains available at `/update`.

## Hardware baseline retained

- ESP32-WROOM-32U
- 64 reed switches in an 8×8 matrix
- 64 WS2812B LEDs; data GPIO 2; GRB order
- Rows: 13, 14, 16, 17, 18, 19, 21, 22
- Physical columns: 23, 25, 26, 27, 32, 33, 4, 5
- The documented logical A–H column mapping is 27, 4, 5, 23, 32, 26, 33, 25

The logical file mapping is not the same as the physical column order. Saved mappings/calibration must be checked before rewiring.

## Validation limits

The supplied V20 validation file reports browser JavaScript checks, web-asset consistency checks, and selected source-level tests. It explicitly marks the full ESP32 Arduino build, physical flashing, router compatibility, reed-matrix sleep sensing, LED current, deep-sleep current, and wake timing as not yet tested on the physical ESP32-WROOM-32U.

Do not describe V20 as physically verified until those checks have been run on the actual board.

## Network security note

The supplied browser firmware updater does not implement an additional web login. A device on the board hotspot or the same LAN may be able to reach the firmware upload endpoint. Keep the board on a trusted network and do not forward its web server to the public internet. Never commit home Wi-Fi passwords or tokens.

## Repository import status

The V19 and V20 source archives have been inspected and assembled into a separate LumiChess V1 source package. The full firmware files and generated web assets are **not yet committed in this GitHub repository**; the repository documentation must not be mistaken for a completed firmware import.


## V20.1 calibration hardening patch

The supplied V20 source was patched for more conservative 64-square calibration:

- A capture requires exactly one raw physical reed activation and exactly one activation confirmed by both reads.
- The same physical row/column intersection must remain active over three consecutive complete matrix scans.
- A multi-hit, unstable reading, or changing intersection is rejected. No calibration entry is saved for that step.
- The rejection message includes raw/confirmed counts, row/column masks, and the physical R/C intersections with their GPIO pairs.
- While calibration is running, magnet test readings are not forwarded as chess-position changes.
- Starting a new calibration disables overlapping manual/single-magnet diagnostic modes.

The calibration can discover a consistent row/column permutation. It cannot fix a physical short, damaged reed, bridged solder pad, misplaced wire, or arbitrary matrix ghosting. Multi-hit results must be investigated electrically; do not bypass rejected captures.

## V20.1 validation status

Inline browser JavaScript syntax, literal HTML IDs, and byte-for-byte decompression of the five embedded web assets passed in the source package review. The full ESP32 Arduino compile and all physical board tests remain unverified. Run Arduino IDE Verify before upload.

The V20 Wi-Fi mode remains AP+STA: the `Smart Chess` hotspot stays enabled while the ESP32 also joins a home 2.4 GHz router. V20 deep sleep remains timer-polled (1–30 second interval), not immediate GPIO wake.
