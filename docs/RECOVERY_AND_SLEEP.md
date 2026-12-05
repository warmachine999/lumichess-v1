# Deep Sleep, Wake, and Firmware Recovery

## Read this before enabling sensor-pattern sleep

Deep sleep is disabled by default. When enabled, LumiChess watches selected reed-switch squares and sleeps after the selected pattern is absent for the configured idle time.

### What turns off during deep sleep?

Wi-Fi, the local web server, mDNS, and the RGB LEDs are unavailable while the ESP32 sleeps. The firmware enables an RTC timer wake, then the chip wakes and samples the configured sensor pattern. If the pattern is absent, the firmware returns to deep sleep. If it is present, the normal application starts.

This is timer polling, not an instant reed-switch edge wake. Detection can take up to the chosen 1–30 second timer interval, plus the repeated confirmation reads and normal boot time.

ESP32 deep sleep powers down the CPUs, most RAM, and digital peripherals. Wi-Fi connections are not maintained. The application restarts after wake, so RAM-only game state is lost; settings saved in Preferences remain. See [Espressif ESP32 sleep modes](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/sleep_modes.html).

## V20.2 safeguards

- Deep sleep is OFF by default.
- Marker squares are rejected if calibration learned they are phantom cross-trigger targets.
- Saved sleep settings are automatically disabled at boot if a now-known phantom target is in the marker mask.
- A successful marker wake gives a 120-second awake recovery window.
- A physical reset/power-up gives a 120-second awake recovery window.
- Settings includes **Disable Sensor Deep Sleep Now**, which saves sleep OFF immediately.
- Home Wi-Fi being connected prevents sensor-pattern sleep.

## Recovery after unexpected sleep

### A. Use the selected marker pattern

Place the configured marker pattern on the board and wait for the next timer poll. If it matches, the firmware starts fully and provides a 120-second recovery window. Join the Smart Chess hotspot and disable or reconfigure sleep in Settings.

### B. Press RESET/EN or power-cycle

A physical reset or power-up is an escape hatch. The application boots, starts the ESP32 hotspot, and provides a 120-second recovery window before automatic standby may re-arm. Open http://192.168.4.1/ and choose **Disable Sensor Deep Sleep Now**.

### C. Upload through the ESP32 ROM bootloader

The factory ROM serial bootloader is separate from the LumiChess application. On a typical development board with BOOT and EN buttons:

1. Connect USB to the computer and select its serial port.
2. Hold **BOOT** (GPIO0).
3. Tap **EN/RESET** while holding BOOT.
4. Release BOOT after reset, then upload a known-good sketch from Arduino IDE.

Espressif documents that GPIO0 must be low during reset to enter the serial bootloader. GPIO2 must also be floating or low during download mode. LumiChess uses GPIO2 for LED data, so check attached circuitry if the board will not enter bootloader mode. See [Espressif Boot Mode Selection](https://docs.espressif.com/projects/esptool/en/latest/esp32/advanced-topics/boot-mode-selection.html).

This method requires a working USB-to-UART path and accessible BOOT/EN controls (or access to the equivalent GPIO0/EN signals). It does not depend on the LumiChess web server or its saved sleep configuration.

## Recommended first sleep test

1. Keep a separate copy of the V20.2 source package.
2. Upload and test with deep sleep OFF.
3. Complete sensor calibration and verify raw/corrected sensor views.
4. Test the proposed marker squares by themselves. Do not select a learned phantom target.
5. Begin with a short poll interval and short absent-pattern time while monitoring Serial Monitor.
6. Confirm a successful marker wake restores the hotspot.
7. Confirm a physical reset also restores the hotspot.
8. Test **Disable Sensor Deep Sleep Now** before relying on standby.

Do not enable sleep until calibration and a manual USB upload have been confirmed on the actual board.

## Important limits

Firmware correction can handle stable and repeatable directed extra hits learned from calibration. It cannot repair shorted wiring, damaged switches, bridged copper, unstable contacts, or unpredictable changes in the physical sensor matrix.
