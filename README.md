# Jonsbo TF3-360SC Custom Theme Designer & Live Dashboard

A lightweight, real-time telemetry dashboard and visual drag-and-drop theme designer for the **Jonsbo TF3-360SC AIO Liquid Cooler** (3x 640x180 Fan LCDs + 1x 480x640 Pump LCD) on Windows (~0.2% CPU, ~50 MB RAM).

## Screenshots (v1.2)

| Overview & Per-Element Colors | Sensor & Widget Selection | Custom Color Picker |
| :---: | :---: | :---: |
| ![Overview](screenshots_v1.2/01_designer_overview_v1.2.png) | ![Widgets](screenshots_v1.2/03_widget_dropdown_v1.2.png) | ![Color Picker](screenshots_v1.2/04_element_color_picker_v1.2.png) |

## What is New in v1.2
- **Per-Element Custom Colors:** Assign individual colors (HEX input + full color picker) to every text, bar, or widget.
- **New Graphic Widgets:** Circular Donut Rings, 270° Arc Gauges, Vertical Bars, Segmented LED Bars, Live Sparkline History Graphs, and Accent Divider Lines.
- **Visual Mouse Drag & Drop + Alignment Grid:** Drag widgets directly on the canvas with a toggleable 5 px snap grid and arrow-key fine nudging (1 px / 5 px).
- **Bilingual UI (EN / DE):** Switch seamlessly between English and German right in the top bar.
- **Native Elgato Stream Deck Plugin:** Switch themes, toggle hardware display backlight off (0%), and adjust brightness.

## Quick Start
1. Open **HWiNFO64** in *Sensors-only* mode with **Shared Memory Support** enabled.
2. Ensure the Jonsbo USB display interfaces use a **WinUSB** driver.
3. Run **JonsboLiveDashboard.exe** (background service) and **JonsboThemeDesigner.exe**.
4. Profiles, custom backgrounds, and Stream Deck .bat shortcuts are saved in `%USERPROFILE%\Documents\JonsboCustom`.

## Credits & Acknowledgments
- **Fan LCD USB Protocol (43a8:0e61):** Based on the reverse-engineered `jonsbo_fan_lib` by purplebrain23 (`jonsbo-tf3-linux-driver`, MIT License), adapted and ported to Windows with `pyusb` & `libusb`.
- **Pump LCD Protocol (480x640):** Inspired by the community `turing-smart-screen-python` serial/USB protocol.

---

☕ **Support this free project:** [https://ko-fi.com](https://ko-fi.com/customparts57)
