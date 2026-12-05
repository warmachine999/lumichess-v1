# One-way Reed-Sensor Calibration

## Reported behavior

A magnet at A can produce a raw A+B pattern, while a magnet at B alone produces B. That asymmetric behavior is the target case for this calibration.

The ESP32 software cannot make a physical input pin read HIGH by itself. The raw GPIO result may be affected by scan configuration, mapping assumptions, wiring/matrix paths, switch position, magnetic coupling, electrical leakage, or a physical fault. The symptom alone does not prove which cause applies.

## V20.2 method

The old hard-coded square-suppression table is no longer applied. Instead, the firmware records the complete physical sensor signature for every prompted logical square.

1. Remove all chess pieces and loose magnets.
2. Start the 64-square calibration in the hardware console.
3. Place one test magnet on the prompted square and hold it still.
4. The scanner reads one physical row at a time. Other row pins are released to high impedance; columns remain inputs.
5. The raw first-read signature must exactly match the double-read-confirmed signature.
6. That full signature must repeat unchanged over three complete scans.
7. After all 64 prompts, the global solver must find exactly one row/column mapping.

A stable signature can include multiple physical intersections. This allows the learner to record a directional A→A+B pattern rather than rejecting it as an invalid one-hit reading.

## What correction does

The firmware learns directed extra targets from each prompted square. During normal operation, it can remove a learned extra target from the interpreted board while keeping raw snapshots visible. A target that was already accepted as a real occupied square is preserved.

If B alone is placed and the pattern is only B, it is not suppressed by an A→B rule because A is not active.

## Unavoidable ambiguity

If a real B piece placed beside A creates exactly the same raw A+B signature as A's one-way cross-trigger, the ESP32 receives identical data in both cases. An already accepted B is preserved, but a newly placed B may be suppressed until A is removed. No software can distinguish two physically different situations that produce the same sensor input.

The learner refuses incomplete, unstable, or globally ambiguous signatures; it does not guess a mapping.

## What software cannot repair

A short, bridged copper pad, damaged reed, bad connector, unstable solder joint, intermittent contact, or unpredictable physical magnetic interaction needs physical diagnosis. Use the RAW sensor view to see the actual input pattern. Do not bypass a rejected calibration.


## Deep-sleep interaction

Starting a fresh 64-square calibration or clearing calibration immediately disables sensor-pattern deep sleep and saves OFF to Preferences. This prevents an old marker pattern from remaining armed while the board map is being replaced. After all 64 signatures solve to one unique mapping, the user may explicitly enable sleep again.
