# Jonsbo TF3-360SC Custom Theme Designer & Live Dashboard

Freeware alternative theme editor and real-time hardware dashboard for the **Jonsbo TF3-360SC** 360mm AIO Liquid Cooler (`3x 640x180` Fan Displays + `1x 480x640` Pump Display).

No Python installation required — just extract and run!

## Quick Start
1. **Close official Jonsbo software** completely (including system tray) so the USB displays are free.
2. Start **[HWiNFO64](https://hwinfo.com)** (Sensors-only) and enable **Gadget / VSB reporting** in Settings for your sensors.
3. Run **`JonsboLiveDashboard.exe`** (runs in background and drives all 4 USB displays).
4. Run **`JonsboThemeDesigner.exe`** to customize titles, colors, widgets, and backgrounds, and export `.bat` files for your Stream Deck.

> **Note on Windows SmartScreen:** Because these executables are not commercially code-signed, Windows Defender SmartScreen may show a warning on first launch (*More info -> Run anyway*).

## Support & Feedback
Found a bug or have a feature request? Open an **Issue** in this repository!

[![Support on Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-ff5e5b?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/customparts57)

---
Copyright (c) 2026 Dominik Messerschmidt (Customparts57)

## Screenshots

| Standard Layout (0°) | Rotated Layout (90° Front Fans & Landscape Pump) |
| :---: | :---: |
| ![Main Overview](screenshots/01_main_overview.png) | ![Rotated Layout](screenshots/02_rotated_90deg.png) |

| Sensor Selection | Widgets & Gauges | Metrics |
| :---: | :---: | :---: |
| ![Sensors](screenshots/03_sensors_dropdown.png) | ![Widgets](screenshots/04_widgets_dropdown.png) | ![Metrics](screenshots/05_metrics_dropdown.png) |

## Credits & Acknowledgments
* **Fan LCD USB Protocol (43a8:0e61):** Based on the reverse-engineered jonsbo_fan_lib by [purplebrain23](https://github.com/purplebrain23/) (jonsbo-tf3-linux-driver, MIT License), adapted and ported to Windows with pyusb & libusb.
* **Pump LCD Protocol (480x640):** Inspired by the community [turing-smart-screen-python](https://github.com/mathoudebine/turing-smart-screen-python) serial/USB protocol.
* **Windows USB Driver Note:** The libusb runtime is bundled inside JonsboLiveDashboard.exe. On Windows, the Jonsbo USB display interfaces must use a **WinUSB** driver (via the official Jonsbo software/driver or [Zadig](https://akeo.ie)).
