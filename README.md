# Weather Paper — firmware releases

Flashable firmware only. Source lives offline; this repo exists to hand out builds.

## Download

Grab the files from the [latest release](../../releases/latest).

Two builds, two file types each:

| Build | File | Use |
|---|---|---|
| **Weather Paper** (5.79" panel) | `weather-paper-vX.Y.Z-factory.bin` | First flash over USB — full image including bootloader and partitions |
| | `weather-paper-vX.Y.Z-ota.bin` | Update over the air / web installer — app partition only |
| **Weather Paper Mini** (smaller build) | `weather-paper-min-vX.Y.Z-factory.bin` | First flash over USB |
| | `weather-paper-min-vX.Y.Z-ota.bin` | Update over the air |

## All versions

Every release carries its own `factory` and `ota` binaries for **manual download** — no OTA required, just grab the file and flash it:

| Version | Date | Highlights |
|---|---|---|
| [v1.1.9](../../releases/tag/v1.1.9) | 2026-12-24 | Day length; sunrise/sunset centering |
| [v1.1.8](../../releases/tag/v1.1.8) | 2026-12-21 | Battery-safe holder screen |
| [v1.1.6](../../releases/tag/v1.1.6) | 2026-12-14 | Black-band freeze fix |
| [v1.1.5](../../releases/tag/v1.1.5) | 2026-12-13 | US-only geocoding; rotate-180 |
| [v1.1.4](../../releases/tag/v1.1.4) | 2026-12-01 | simwidgets.com footer |
| [v1.1.3](../../releases/tag/v1.1.3) | 2026-12-01 | Version on splash; OTA rollback |
| [v1.1.2](../../releases/tag/v1.1.2) | 2026-12-01 | Compact settings table |
| [v1.1.1](../../releases/tag/v1.1.1) | 2026-12-01 | Manual OTA update |
| [v0.1.0](../../releases/tag/v0.1.0) | 2026-11-14 | Initial builds |

## Flashing

**Factory image (USB):** connect the board over USB-C, put it in download mode, then flash
the factory binary at offset `0x0` (`0x1000` for some ESP32 variants) with `esptool.py`,
or drag it into the ESPHome web installer / any ESP32 flasher that accepts a merged image.

**OTA image:** use the device's own update page, or `esphome upload` with the OTA binary.
The OTA file does **not** include the bootloader — a board that has never been flashed
needs the factory image first.

## Checksums

Every release lists MD5 sums in its notes so you can verify a download before flashing.
