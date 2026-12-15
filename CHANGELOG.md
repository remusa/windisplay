# Changelog

All notable changes to this project will be documented in this file.

## [0.3.25-fork.3] - 2026-12-15

- Sync upstream PR #20 (zpix1/windisplay): configurable global brightness shortcuts with F14/F15 defaults, shortcuts Windows cannot register are reported in Settings, Settings dialog scrolling/layout improvements. Merged via upstream-sync PR #2; fork versioning kept (`0.3.25-fork.2` -> `0.3.25-fork.3`).

## [0.3.25-fork.2] - 2026-12-14

- Display-change UI reveal no longer steals foreground. With `showUIOnMonitorChange` enabled, `WM_DISPLAYCHANGE` called the tray reveal path (`unminimize` + `show` + `set_focus`). When the mode switch was a game entering exclusive fullscreen, the activation loss made the game read D3D device-lost and minimize itself (apollo + Vanquish, measured 2026-12-14: fg flipped to WinDisplay ~2s after the switch to 1920x1080@60, game iconic at (-21333,-21333) refusing restore). Display-change reveals now reposition the parked window on-screen without activating it; tray clicks still focus as before.

## [0.3.25-fork.1] - 2026-09-18

- Persist the per-monitor scale in the encoding Windows actually uses. `HKCU\Control Panel\Desktop\PerMonitorSettings\<monitor>\DpiValue` is a step offset from the display's recommended scale (0 = recommended, negative = steps below), not an absolute DPI. Writing `scale_percent * 96 / 100` (144 for 150%, 192 for 200%) put the value far out of range, and the next time Windows re-read it (monitor reconnect, input switch, wake, logon) it clamped to the display's maximum scale - 350% at 3840x2160 - with the mode falling back too (240Hz -> 60Hz). The value written is now the same recommended-relative step that is already sent in the `SET_DPI_SCALE` packet.

## [0.3.22] - 2026-11-15

- Add configurable global brightness shortcuts, with F14/F15 as defaults
- Report shortcuts that Windows cannot register in Settings
- Improve Settings dialog scrolling and layout

## [0.3.24-fork.1] - 2026-09-14

- Fix startup crash (exit 101): remove updater plugin registration and capability, the fork ships no updater config/signing keys

## [0.3.23-fork.1] - 2026-09-14

- Revert VideoOutputTechnology mapping to true D3DKMDT values per `d3dkmdt.h` (DVI=4, HDMI=5, DisplayPort external=10); the 0.3.22-fork.1 mapping was wrong
- Fix monitor identity: match EDID entries against live DisplayConfig target identity (EDID product code + UID) instead of trusting the GDI monitor DeviceID, which can be a stale ghost after topology/power changes and mislabeled the active display
- Add EnumDisplayMonitors fallback for display detection to find monitors missed by EnumDisplayDevicesW when DISPLAY_DEVICE_ATTACHED_TO_DESKTOP is not set

## [0.3.22-fork.1] - 2026-09-13

- Fix VideoOutputTechnology mapping: values 1-7 were shifted vs D3DKMDT standard (e.g., VOT=5 is DVI not HDMI)
- Add EnumDisplayMonitors fallback for display detection to find monitors missed by EnumDisplayDevicesW when DISPLAY_DEVICE_ATTACHED_TO_DESKTOP is not set (fixes missing monitors on DisplayPort)

## [0.3.21] - 2026-06-09

- [#18](https://github.com/zpix1/windisplay/pull/18) Improve tray responsiveness, expose an option to hide controls when the window loses focus, and disable brightness controls while HDR is enabled by @Cesarsk
- Minimal CSS and label fixes
- Monitor rotation icon fixes

## [0.3.20] - 2026-04-02

- [#16](https://github.com/zpix1/windisplay/pull/16) Improve brightness responsiveness and add theme toggle by @Cesarsk

## [0.3.19] - 2026-02-03

- Made changes persistent (writes to registry)
- Fixed a bug where the refresh rate might not update
- Added a new setting to hide the start notification

## [0.3.18] - 2025-12-28

- Added more animations and an error toast
- Fixed a bug where the CLI had no output in release builds

## [0.3.17] - 2025-12-08

- Added power toggle for monitors
- Added controls to rotate and mirror monitors

## [0.3.16] - 2025-11-26

- Suppressed useless error alerts

## [0.3.15] - 2025-11-11

- [#10](https://github.com/zpix1/windisplay/issues/10) ARM64 Build

## [0.3.14] - 2025-11-09

- Added auto update feature, check settings page
- Fixed bug where auto-start started app in console mode

## [0.3.13] - 2025-11-01

- Fixed windoow hide bug

## [0.3.11] - 2025-11-01

- Added settings page
- Added option to keyboard brightness keys for brightness control
- Added option to show controls when a monitor is connected or disconnected

## [0.3.10] - 2025-11-01

- Orientation control now uses selector, no cycling through options
- Reactive updates, no need to restart / reload app to see changes when adding / removing monitors
- CLI support - automate and create bind for WinDisplay as you like

## [0.3.8] - 2025-10-11

### Added

- [Input source selector for monitors](https://github.com/zpix1/windisplay/pull/5)

### Changed

- Updated PagedSelect component UI
- Improved input icons

### Fixed

- Display enumeration improvements

## [0.3.6] - 2025-09-05

### Fixed

- Start at login functionality
- Notification on application start

## [0.3.5] - 2025-08-16

### Fixed

- Build process improvements

## [0.3.4] - 2025-08-16

### Fixed

- Various bug fixes

## [0.3.3] - 2025-08-16

### Fixed

- Minor improvements

## [0.3.2] - 2025-08-16

### Fixed

- WMI integration issues

## [0.3.1] - 2025-08-16

### Fixed

- Windows 10 compatibility fixes
- General stability improvements

## [0.3.0] - 2025-08-16

### Changed

- Major refactoring and improvements

## [0.2.0] - 2025-08-16

### Added

- Significant feature additions

## [0.1.5] - 2025-08-16

### Changed

- Version update

## [0.1.4] - 2025-08-16

### Added

- About dialog
- HDR support

## [0.1.3] - 2025-08-16

### Added

- Basic features implementation

## [0.1.2] - 2025-08-15

### Added

- Icon improvements
- UI enhancements

### Fixed

- Scale functionality improvements

## [0.1.1] - 2025-08-11

### Added

- Identify monitors feature
- Brightness control
- Resolution and refresh rate sliders

### Changed

- Code refactoring
- UI improvements

## [0.1.0] - 2025-08-10

### Added

- Initial release
- Change resolution and refresh rate from system tray
- Change monitor brightness
- Change monitor orientation
- Enable and disable HDR
- Change scale without logging out
