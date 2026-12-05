# LumiChess V1 V20.2 Changelog

## Sensor matrix
- Replaces fixed-coordinate ghost suppression with measured directed signatures.
- Records the complete physical raw signature for every prompted square.
- Requires first-read and double-read-confirmed signatures to match.
- Requires the same signature across three full scans.
- Allows stable multi-intersection signatures up to 16 active intersections.
- Requires exactly one global row/column mapping solution.
- Leaves raw diagnostics visible and applies learned correction only to the interpreted board.
- Preserves previously accepted real occupancy.
- Prevents calibration moves from changing the live chess position.

## Wi-Fi
- ESP32 hotspot starts by default.
- Home Wi-Fi connection requires an explicit Settings action.
- Saved credentials alone do not authorize auto-join.
- The ESP32 hotspot remains available when Home Wi-Fi is enabled.
- Home Wi-Fi can be disabled to return to hotspot-only mode.
- A connected Home Wi-Fi session prevents sensor-pattern deep sleep.

## Sensor-pattern deep sleep
- Disabled by default and rejected until a complete, unique 64-square calibration is saved.
- Starting or clearing calibration immediately saves sensor sleep OFF.
- User-selected logical square mask with ALL/ANY match rule.
- Timer poll interval: 1–30 seconds.
- Absent-pattern delay: 3–120 seconds.
- Learned phantom-target squares are rejected as wake markers.
- Previously saved unsafe marker settings are disabled at boot.
- Persistent Disable Sensor Deep Sleep Now action.
- 120-second recovery grace after successful marker wake and physical reset/power-up.

## Known limits
The firmware can filter stable repeatable one-way extra hits; it cannot repair a short, damaged reed, bridged pad, loose wire, or unstable input. If A's one-way raw pattern is exactly the same as placing two real pieces on A and B, software cannot distinguish those situations perfectly.

Deep sleep powers down Wi-Fi, web access, and LEDs. Wake uses timer polling, not an immediate reed-switch edge interrupt. RAM-only game state is lost after deep-sleep restart.
