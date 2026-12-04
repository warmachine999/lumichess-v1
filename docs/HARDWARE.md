# LumiChess V1 — Hardware Overview

## Core hardware

- ESP32-WROOM-32U development board
- 64 reed switches arranged as an 8-row × 8-column matrix
- 64 WS2812B individually addressable RGB LEDs
- Magnetic chess pieces
- Regulated power supply sized for the LED load

## How it works

1. A magnet inside a chess piece changes the state of the reed switch under that square.
2. The ESP32 scans the matrix one row at a time and reads the column inputs.
3. The firmware converts physical row/column readings into logical chessboard squares.
4. Chess logic interprets board changes and updates the current position.
5. The LED array provides visual feedback.
6. A phone or computer can connect to the board's local web interface.

## Electrical notes

- LED data is documented on GPIO 2.
- Use a suitable regulated supply for the WS2812B array.
- Connect ESP32 ground and LED power-supply ground together.
- Do not power all 64 LEDs directly from an ESP32 GPIO or assume USB power is sufficient.
- Verify voltage, current capacity, polarity, and LED data direction before powering the board.

## Sensor-matrix cautions

A row/column matrix can show misleading multi-square readings if there is a wiring short, an unintended current path, or a scanning issue. Calibration only records the observed mapping; it cannot repair electrical faults or magnetic interactions.

Test each switch individually, then test combinations, before running full-board calibration.

## V1 / V2 separation

V1 uses reed switches and magnetic sensing. NFC readers, antenna multiplexing, and the LumiMate multi-game PCB are V2 work and must not be assumed compatible with this wiring.
