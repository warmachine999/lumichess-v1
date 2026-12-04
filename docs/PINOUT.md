# LumiChess V1 — Pinout and Matrix Mapping

These assignments are transcribed from the existing Smart Chess V12 documentation and firmware. Confirm them against the exact V19/V20 source and the physical board before changing wiring.

## LED output

| Signal | Assignment |
|---|---:|
| LED data GPIO | 2 |
| LED count | 64 |
| LED type | WS2812B |
| Color order | GRB |

## Physical matrix row outputs

| Row | GPIO |
|---|---:|
| R1 | 13 |
| R2 | 14 |
| R3 | 16 |
| R4 | 17 |
| R5 | 18 |
| R6 | 19 |
| R7 | 21 |
| R8 | 22 |

## Physical matrix column inputs

| Physical column | GPIO |
|---|---:|
| C1 | 23 |
| C2 | 25 |
| C3 | 26 |
| C4 | 27 |
| C5 | 32 |
| C6 | 33 |
| C7 | 4 |
| C8 | 5 |

## Logical files A–H

The documented logical-to-physical column order is **4, 7, 8, 1, 5, 3, 6, 2**.

| Logical file | Physical column | GPIO |
|---|---:|---:|
| A | 4 | 27 |
| B | 7 | 4 |
| C | 8 | 5 |
| D | 1 | 23 |
| E | 5 | 32 |
| F | 3 | 26 |
| G | 6 | 33 |
| H | 2 | 25 |

## Important

- Physical column order and logical A–H order are different.
- Firmware may store a user-calibrated mapping in ESP32 flash.
- A saved mapping can override the default mapping.
- Before changing pins, inspect the exact firmware version and the saved mapping in the hardware console.
- Revalidate all 64 logical squares after any mapping or wiring change.

This is a documented candidate pinout, not a claim that every current assembled board has been electrically verified.
