<div align="center">

# LumiChess V1

### The original physical smart chessboard

**A connected chessboard that reads magnetic pieces, tracks the real position, and uses RGB lighting to guide play.**

![ESP32](https://img.shields.io/badge/Controller-ESP32--WROOM--32U-blue)
![Board](https://img.shields.io/badge/Board-8%C3%978-green)
![Sensors](https://img.shields.io/badge/Sensors-64%20Reed%20Switches-purple)
![Lighting](https://img.shields.io/badge/Lighting-64%20WS2812B-orange)

</div>

---

## Project identity

**LumiChess V1** is the first-generation Smart Chessboard project. It focuses on physical chess: detecting magnetic pieces on an 8×8 board, tracking their positions with an ESP32, and communicating board states through individually addressable RGB LEDs and a local browser dashboard.

This repository is intentionally separate from **LumiMate V2**. V1 keeps the original reed-switch architecture; V2 is the next-generation NFC and offline-AI platform.

## V1 hardware

| Subsystem | Current documented design |
|---|---|
| Controller | ESP32-WROOM-32U |
| Board | 8 × 8 squares |
| Piece detection | 64 reed switches in an 8-row × 8-column matrix |
| Piece markers | Magnets in the chess pieces |
| Lighting | 64 WS2812B RGB LEDs |
| LED data | GPIO 2 |
| Wireless interface | ESP32 local Wi-Fi web interface |
| Dashboard | `http://192.168.4.1/app` in the documented AP build |
| Hardware console | `http://192.168.4.1/` in the documented AP build |

## Intended features

- Physical piece-position detection.
- Chessboard state and move feedback.
- Square highlighting and RGB animations.
- Browser-based chess controls and board mirroring.
- Sensor mapping, calibration, and diagnostics.
- Game history, chess learning, and puzzles.
- Local operation without requiring a cloud chess service.

Feature availability depends on the exact firmware build. A page or control in the dashboard is not proof that the connected hardware or an external service has been tested.

## Architecture

```mermaid
flowchart TD
  A[Magnetic chess pieces] --> B[64 reed switches]
  B --> C[8 x 8 matrix scan]
  C --> D[ESP32-WROOM-32U]
  D --> E[Chess and board logic]
  D --> F[64 WS2812B LEDs]
  D --> G[Local web dashboard]
  G --> H[Phone / PC browser]
```

## Repository structure

```text
lumichess-v1/
├── README.md
├── docs/
│   ├── HARDWARE.md
│   ├── PINOUT.md
│   └── TEST_PLAN.md
└── firmware/
    └── README.md
```

## Firmware status

The original `smart_chess` repository currently documents a V12 single-file sketch. Your later V19/V20 build is the intended source to migrate as the V1 firmware baseline, but that archive has not been supplied in this repository setup session. **Do not treat V12 as the newest V1 firmware.** The firmware folder explains the migration status.

Original repository: [warmachine999/smart_chess](https://github.com/warmachine999/smart_chess)

## Engineering notes

- Confirm the saved row/column mapping against the actual board before rewiring.
- Test all 64 squares individually, including H8.
- Check adjacent-switch activation and matrix ghosting before calibration.
- Do not power the LED array directly from an ESP32 GPIO. Use a suitable regulated LED supply and common ground.
- Record the exact ESP32 board profile, firmware version, and partition setting for every verified build.

## Project boundary

LumiChess V1 is the reed-switch chessboard. The custom NFC PCB, multi-reader experiments, offline AI platform, and multi-game expansion belong in **[LumiMate V2](https://github.com/warmachine999/lumimate-v2)**.

## Project status

This repository starts as the clean V1 project home. Hardware notes are documented; the exact V19/V20 firmware migration and physical validation remain to be completed.
