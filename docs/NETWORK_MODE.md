# LumiChess V20.2 Network Modes

## Default: ESP32 hotspot only

- SSID: Smart Chess
- Password: 12345678
- Direct URL: http://192.168.4.1/
- Chess app: http://192.168.4.1/app
- Hardware console: http://192.168.4.1/dashboard

The firmware does not join a saved router just because an SSID/password is stored. Home Wi-Fi is opt-in.

## Optional: Home Wi-Fi + ESP32 hotspot

From Settings, scan a nearby 2.4 GHz network, enter its credentials, and press Connect. That explicit action persists the opt-in. When connected, the ESP32 hotspot remains available at 192.168.4.1, and Settings displays the numeric address assigned by the home router.

Turn Home Wi-Fi OFF in Settings to return to hotspot-only mode. The saved credentials may remain stored, but the opt-in is disabled.

## Sleep interaction

The firmware intentionally prevents sensor-pattern deep sleep while the home-router connection is active. For sensor-pattern standby, disconnect Home Wi-Fi and use the default ESP32 hotspot mode.

## Security

The browser updater does not have a separate login in this firmware. Keep the board on a trusted local network. Do not forward its HTTP server to the public internet, and never commit home Wi-Fi passwords to GitHub.
