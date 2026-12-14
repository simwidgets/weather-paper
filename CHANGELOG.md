# Changelog

All notable changes to the Weather Paper firmware. The latest firmware is always in [Releases](../../releases/latest).

## [v1.1.6] - 2026-12-14

### Fixed
- Screen freezing black (black band) after extended runtime — the device could go to sleep mid-refresh. The display now waits for the refresh to finish before sleeping.

## [v1.1.5] - 2026-12-13

### Fixed
- Weather not loading for some ZIP codes — the geocoder could match a foreign postal code (e.g. 50266 → Spain), which NWS can't resolve. Now geocodes US-only and self-heals any stale non-US location.
- "Rotate 180" did nothing (the display driver applied rotation twice).

### Changed
- Rotate 180 now inverts the side controls (MENU/EXIT and the wheel) to match the flipped orientation.
- Factory Reset now wipes the SD card (state, history, and log files), not just `config.txt`.

## [v1.1.4] - 2026-12-01

### Changed
- "simwidgets.com" added under the SETTINGS title.

## [v1.1.3] - 2026-12-01

### Added
- Version on the splash screen.
- Same-version guard — shows "Firmware Already Up to Date" instead of re-downloading.

### Fixed
- OTA rollback — the new app marks itself valid on boot before the first deep sleep.

## [v1.1.2] - 2026-12-01

### Changed
- Compact centered settings table (inverted selected row).

## [v1.1.1] - 2026-12-01

### Added
- Manual OTA update from Settings → "Firmware Update" (dual-slot, with a "connect to power" confirm).
- Firmware URL override (`[firmware]` / `url=...` in `config.txt`) to pull from a mirror.

### Changed
- Precipitation % shifted 1 px right in the forecast icons.
- Smiley face on the "Loading Weather" screen.

## [v0.1.0] - 2026-11-14

- Initial firmware builds for Weather Paper (5.79" panel) and Weather Paper Mini.
