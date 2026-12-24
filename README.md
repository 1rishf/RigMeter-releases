# RigMeter

RigMeter turns a 3.5-inch USB sensor display (480×320) into a custom hardware dashboard for a Windows PC. It replaces the vendor software with a clean layout you can edit yourself: temperatures, load, power, fans, memory, disks, network speed, in-game FPS, a clock and the weather.

It is built for the small USB-C displays sold as TURZX or Turing Smart Screen. RigMeter is an independent project and is not affiliated with the makers of those displays.

![Vertical layout](docs/screen-vertical.png)

## Download

**[Download RigMeter-Setup.exe](https://github.com/1rishf/RigMeter-releases/raw/main/download/RigMeter-Setup.exe)** (about 21 MB; the current version is listed in [latest.json](latest.json))

1. Close the vendor display software and disable the display in AIDA64 if you use it.
2. Run the installer and pick a folder.
3. Start RigMeter. The settings window opens and the icon appears in the tray.

The installer is not code-signed, so Windows SmartScreen will warn about an unknown publisher: choose **More info → Run anyway**. The current version and the SHA-256 checksum of the installer are in [latest.json](latest.json).

## What it shows

- **CPU and GPU blocks.** Temperature is drawn as a thermometer with a large number, load as a ring, so the two are never confused. Power, clock, fan speed and model name sit next to them.
- **GPU memory temperature** next to the GPU core temperature.
- **FPS** of the game in the foreground. The row appears while a game is running and disappears when it is not.
- **Disks** with their type (NVMe, SSD, HDD), memory and motherboard temperatures.
- **Network** speed, with the connection type (LAN or Wi-Fi) detected automatically.
- **Clock, date and current weather** (Open-Meteo, no account needed).
- **Power outage countdown for Ukraine**: time until the next scheduled power cut or until power returns, for your region and queue.

## Layouts and themes

Layouts and colors are stored separately.

- A **layout** says which blocks are on the screen and where. Vertical and horizontal layouts are included.
- A **theme** holds the palette, the font and the corner radius. Any theme works with any layout. Colors can be solid, gradients, or change with the sensor value.

Both are plain JSON files, and the settings window edits them live: drag blocks on the preview, pick colors, switch fonts.

![Settings window](docs/settings-window.png)

## Requirements

- Windows 10 or 11, 64-bit.
- The app is available in **English, Russian and Ukrainian** and follows the Windows language. Text on the display itself is always English.
- A 3.5" USB display of the TURZX / Turing Smart Screen family that shows up as a COM port.
- For CPU, disk and motherboard temperatures: administrator rights and the PawnIO driver (`winget install PawnIO`), or AIDA64 with shared memory enabled. GPU data, memory, network and CPU load work without them.
- For FPS: administrator rights.

Only one program can hold the display's COM port. Close the vendor software and disable this display in AIDA64 before starting RigMeter.

## Status

This is an early version. The display output, layouts and settings window are covered by automated tests against a display emulator. Hardware sensor reading and FPS capture depend on the particular PC and have had limited real-world testing so far.

## Third-party components

RigMeter bundles Python, Pillow, NumPy, psutil, pyserial, pystray, pythonnet, LibreHardwareMonitor (MPL 2.0), Intel PresentMon (MIT) and fonts under the SIL Open Font License. Weather data comes from Open-Meteo (CC BY 4.0). Outage schedules come from the open outage-data-ua project (MIT), an unofficial copy of the schedules published by DTEK; queue lookup by address uses the public Yasno service.

## Changes

See [CHANGELOG.md](CHANGELOG.md).

## License

© 2026 1rishf. All rights reserved. See [LICENSE](LICENSE). This repository contains releases only; the source code is not published.
