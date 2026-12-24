# Changelog

All notable changes to RigMeter are listed here. Versions follow [Semantic Versioning](https://semver.org/).

## 0.1.0 – 2026-12-24

First release.

### Display
- Output to 3.5" USB displays (480×320) over the COM port, vertical and horizontal, including flipped orientations. Only the changed parts of the frame are sent.
- CPU and GPU blocks: temperature as a thermometer with a large number, load as a ring, plus power, clock, fan speed and the model name.
- GPU memory temperature next to the GPU core temperature.
- In-game FPS through Intel PresentMon. The row shows up only while a game is running; the counter starts only when FPS is in the layout and can be switched off.
- Disk temperatures with the disk type, memory and motherboard temperatures, RAM and VRAM usage.
- Network speed with automatic LAN / Wi-Fi detection.
- Clock, date and current weather from Open-Meteo.

### Customization
- Layouts and color themes in separate JSON files; any theme works with any layout.
- Colors as solid values, gradients, or scales that follow the sensor value.
- Seven built-in fonts, including the system Segoe UI, and support for your own font files.
- Four layouts (vertical, horizontal and a classic variant of each) and four themes.

### Application
- Settings window in Windows 11 style with a live preview, drag-and-drop blocks and undo.
- Installer with a choice of folder, a Start menu shortcut and optional autostart.
- Settings are kept in the user profile and survive updates.
