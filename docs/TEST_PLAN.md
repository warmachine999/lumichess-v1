# LumiChess V1 — Test Plan

Mark an item complete only after testing it on the actual board. Record firmware version, board selection, and test result.

## Build and startup

- [ ] Compile the exact V1 firmware with the selected ESP32 board profile.
- [ ] Record flash usage, RAM usage, and partition setting.
- [ ] Upload and confirm normal boot.
- [ ] Record Serial Monitor output at 115200 baud.
- [ ] Connect to the intended local Wi-Fi mode.
- [ ] Load the dashboard and hardware console.

## Reed-switch matrix

- [ ] Test every switch from A1 through H8 individually.
- [ ] Confirm H8 works reliably.
- [ ] Confirm one magnet activates only its intended square.
- [ ] Check that neighboring squares do not activate together.
- [ ] Test multiple occupied squares.
- [ ] Confirm row and column masks match physical readings.
- [ ] Verify logical A–H mapping.
- [ ] Verify saved mapping survives a restart.

## RGB lighting

- [ ] Test all 64 LEDs.
- [ ] Confirm square-to-LED orientation.
- [ ] Confirm serpentine/reversed-row wiring if used.
- [ ] Test brightness and color controls.
- [ ] Check supply voltage and temperature during a full-brightness test.

## Chess and browser behavior

- [ ] Test legal movement for every piece.
- [ ] Test castling, en passant, and promotion.
- [ ] Test check, checkmate, and stalemate.
- [ ] Confirm illegal moves are rejected.
- [ ] Test the dashboard on desktop and phone.
- [ ] Confirm the physical board mirror agrees with the actual board.

## Diagnostics and recovery

- [ ] Test sensor calibration and saved calibration.
- [ ] Test mapping reset and reload.
- [ ] Confirm the board recovers after Wi-Fi reconnect.
- [ ] Confirm restart does not silently change the board mapping.

## Release record

For every release, record:
- Firmware filename and version.
- Git commit.
- ESP32 board profile and partition.
- Libraries and versions.
- Compile result.
- Hardware test results.
- Known bugs and limitations.
