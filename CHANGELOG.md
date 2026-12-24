# Changelog

All notable changes to RigMeter are listed here. Versions follow [Semantic Versioning](https://semver.org/).

## 0.2.1 – 2026-12-24

### Added
- A power outage block for Ukraine: a countdown to the next scheduled power cut ("Off in") or to power coming back ("On in"). It can be a block of its own or sit next to the time instead of the date. The schedule comes from the open outage-data-ua project and refreshes every 5 minutes. During emergency outages the countdown follows the published schedule and is marked with a red "Emergency".
- Region and queue for the outage block are chosen in the Weather section. For Kyiv the queue can be found by address through Yasno.
- A combined block with time, date, weather icon and outdoor temperature in one line, with a new "horizontal-simple" layout built around it. Its parts can be reordered, and the date can be switched off to make the block narrower.
- Colors of a single block: main color, card, text, labels, gauge and temperature colors can be set for one block without touching the theme.
- Bars under the rows of a CPU/GPU block, and a "large numbers only" style.
- RigMeter.exe in the program folder to start the app by hand; shortcuts now point to it.
- The layout editor snaps blocks to the center of the screen and to the centers of other blocks, with dashed center lines while a block is being moved.

### Changed
- Memory and video memory show "used / total" in block rows and lists as well.
- The weather caption names what the icon shows (sunny, cloudy, rainy, snowy, windy) and can be switched off to leave only the icon and the temperature.

### Fixed
- The settings window showed a generic globe icon instead of the app icon.
- Exiting from the tray now closes the settings window as well.
- Clicking the tray icon several times no longer opens several settings windows; the existing one comes to the front.
- Folders opened from the app appear in front of the settings window, and a folder that is already open is brought forward instead of being opened again.

## 0.2.0 – 2026-12-24

Layout editor, languages and readability, based on the first feedback.

### Added
- The app follows the Windows language: English, Russian and Ukrainian. It can also be chosen by hand in the App section. The installer picks its language the same way.
- Snapping in the layout editor: a block being moved or resized sticks to the edges of other blocks, to equal gaps and to the screen margins, with guide lines. Hold Alt to turn it off.
- An Align button that lines up nearly matching block edges and makes the gaps equal, and an optional grid over the preview.
- Rows inside a block can be reordered by dragging or with Alt+Up / Alt+Down.
- Memory and video memory show the total next to the used amount, for example "15.1 / 32 GB". The total comes from the system or from the Maximum field.

### Changed
- All text on the display is now in English, including the date and the weather.
- In a narrow or tall CPU/GPU block the rows move below the main readings, so blocks can be made vertical on a horizontal display. An arc block does the same with its rows.
- The load ring is larger and its number is close in size to the temperature number.

## 0.1.1 – 2026-12-24

First fixes after running on real hardware.

### Changed
- Themes now use a pure black background, neutral dark cards and brighter secondary text, so the screen stays readable from the side and in a lit room. Dark tinted colors showed up as a purple glow on the panel.
- Small labels are drawn in bold and are slightly larger.
- Built-in layouts and themes that you have not edited are updated automatically with the program. Edited ones are left alone.

### Added
- A notice when the program runs without administrator rights, with a restart button, and an option to always start with them.
- A diagnostics report in the Sensors section: every sensor the program can see on the PC plus the recent log, ready to copy or save.

### Fixed
- Disk temperature could show a fixed threshold value (for example 70°) instead of the current temperature.
- Without administrator rights CPU power and clock were shown as 0 instead of "no data".
- A GPU without a memory temperature sensor no longer shows an empty VRAM thermometer.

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
