# LumiChess V1 Firmware

This folder is reserved for the verified V1 firmware source.

## Migration status

The old public repository `warmachine999/smart_chess` currently contains:

`firmware/SmartChess_V12_COMPLETE_SINGLE_FILE.ino`

Your later V19/V20 archive is the intended V1 firmware source for migration. It was not attached during creation of this repository, so it has not been copied here.

**Do not rename V12 as V19 or V20.** When the exact archive is available, inspect it, identify the confirmed working sketch, and migrate that source with its libraries, pin mapping, and setup notes.

## Before a firmware release

1. Keep one complete, buildable source version per release.
2. Record the ESP32 board profile and partition setting.
3. Record required Arduino libraries and versions.
4. Compile before tagging a release.
5. Test the full 8×8 sensor matrix and all 64 LEDs.
6. Record known limitations honestly.
