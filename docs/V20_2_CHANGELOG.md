# LumiChess V1 V20.2 Changelog

## Sensor matrix

- Removes use of the old fixed-coordinate ghost suppression table.
- Records the complete raw physical signature for each prompted square.
- Requires the raw signature to match the double-read-confirmed signature.
- Requires the same signature across three full scans.
- Accepts stable multi-intersection patterns (up to 16 hits) so asymmetric A→A+B behavior can be learned.
- Solves the row/column mapping globally and requires exactly one solution.
- Leaves raw diagnostics visible while correcting only the interpreted map.
- Preserves previously accepted occupied squares.
- Does not forward calibration magnet movements into the live chess position.

## Wi-Fi

- ESP32 hotspot starts by default.
- Home router joining is disabled unless Connect is explicitly pressed in Settings.
- That opt-in is stored, so a network the owner deliberately selected can reconnect on later boots.
- ESP32 hotspot stays available when Home Wi-Fi is active.
- Home Wi-Fi can be disabled in Settings.
- Connected Home Wi-Fi prevents sensor-pattern deep sleep.

## Sensor-pattern deep sleep

- Disabled by default.
- Supports selected squares with ALL/ANY logic.
- RTC timer polling from 1–30 seconds.
- Absent-pattern delay from 3–120 seconds.
- Learned phantom-target squares are rejected as wake markers.
- Saved unsafe marker configurations are disabled at boot after calibration.
- A persistent Disable Sensor Deep Sleep Now command was added.
- Successful marker wake and physical reset/power-up provide a 120-second recovery window.

## Known limits

A raw multi-hit caused by a wiring short, bad reed, bridged pad, or unstable matrix path still requires physical repair. If a real B piece plus A produces the same raw pattern as A alone, no software-only method can distinguish the cases perfectly.

Deep sleep powers down Wi-Fi and the browser server and restarts the application on timer wake. It is not immediate sensor-edge wake; volatile game state is not preserved.
