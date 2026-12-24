# Changelog

All notable changes to the Weather Paper firmware. The latest firmware is always in [Releases](../../releases/latest).

## [v1.1.11] - 2026-12-24

### Changed
- Wind direction arrow moved fully inside the dial and enlarged (longer and wider than the cardinal wedges).
- Day-length line raised to sit closer under the Sunset time.

### Fixed
- Firmware update no longer shows "Update failed" / "Check WiFi". On any failure it writes the reason to `log.txt` on the SD card and reboots — landing on the previous version if it truly failed, or the new one if it actually succeeded.

## [v1.1.9] - 2026-12-24

### Added
- Day length below the Sunset time (e.g. "11.92 hours"), centered under the sunrise/sunset block.

### Changed
- Sunrise/sunset block moved right 4px for better centering between the temperature and the wind dial.
- Tightened and raised the sunrise/sunset block so the day length fits above the forecast line.

## [v1.1.8] - 2026-12-21

### Added
- Battery-safe "holder" screen on first boot (no WiFi credentials): shows the SimWidgets mark + "Weather Paper" + "Press any button to start WiFi setup", keeps WiFi OFF, and deep-sleeps so an unconfigured gift device does not sit broadcasting the setup AP on battery. Any button press starts WiFi setup as before.

## [v1.1.7] - 2026-12-21

### Added
- Firmware version shown on the WiFi SETUP screen (bottom-right), so a gift recipient can identify the version before connecting.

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
