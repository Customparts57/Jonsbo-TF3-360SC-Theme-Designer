# Jonsbo TF3-360SC Custom Theme Designer & Live Dashboard

A lightweight, real-time telemetry dashboard and visual theme designer for the **Jonsbo TF3-360SC AIO Liquid Cooler** (`3x 640x180` Fan LCDs + `1x 480x640` Pump LCD) on Windows - built as a fast, bloat-free alternative to the stock Jonsbo software (`~0.2%` CPU, `~50 MB` RAM).

---

## Screenshots

| Standard Layout (0 deg) & Brightness | Rotated Layout (90 deg Front Fans & Landscape Pump) |
| :---: | :---: |
| ![Main Overview](screenshots_v1.1/01_designer_overview_v1.1.png) | ![Rotated Layout](screenshots_v1.1/02_rotation_90deg_v1.1.png) |

| Sensor Selection | Widgets & Gauges | Metrics |
| :---: | :---: | :---: |
| ![Sensors](screenshots_v1.1/05_sensor_list_dropdown_v1.1.png) | ![Widgets](screenshots_v1.1/03_widget_types_dropdown_v1.1.png) | ![Metrics](screenshots_v1.1/04_widget_metrics_dropdown_v1.1.png) |

| Built-in Presets & Hardware `display_off` | Direct Numeric Input & Hardware Dimming |
| :---: | :---: |
| ![Presets & Display Off](screenshots_v1.1/06_presets_and_display_off_v1.1.png) | ![Manual Input & Brightness](screenshots_v1.1/07_manual_slider_input_v1.1.png) |

---

## Key Features

* **True HWiNFO64 Telemetry:** Reads any sensor exposed via HWiNFO64 (*Shared Memory Support* / *Gadget* reporting) for accurate CPU, GPU, RAM, PSU, coolant temperature, and FPS values.
* **Ultra-Lightweight:** Uses only around **0.2% CPU** and **~50 MB RAM** total across both background services.
* **Instant Theme Switching (`~0.5s`):** Changes colors, layouts, brightness, or rotation across all 4 LCD screens almost immediately.
* **Per-Profile Hardware Brightness (`0%` - `100%`) & `display_off`:** Adjusts the hardware LED backlight directly in the designer and saves per profile - including true hardware backlight off (`0%`) with zero dark-room glow.
* **Full Rotation & Custom Backgrounds:** Rotate the 3 fan screens and the pump display independently (`0 deg`, `90 deg`, `180 deg`, `270 deg`) and upload individual background images for each of the 4 displays.
* **Free Element Placement & Direct Numeric Input:** Place and resize text, bars, rings, gauges, and live sparkline graphs with sliders or direct numeric input fields, live preview, and automatic text-fit protection.
* **Stream Deck Integration:** Exports `.bat` files so you can switch themes or turn all displays off with a single button press.
* **Bilingual UI (`DE` / `EN`):** Switch seamlessly between German and English directly inside the Theme Designer.
* **Standalone Windows Executables:** No Python installation required - just extract and run.

---

## Quick Start

1. **HWiNFO64 Setup:** Open HWiNFO64 in *Sensors-only* mode and make sure **Shared Memory Support** (and *Gadget* reporting for the sensors you want to display) is enabled in settings.
2. **USB Driver:** Ensure the Jonsbo USB display interfaces use a **WinUSB** driver (via the official Jonsbo software/driver or [Zadig](https://zadig.akeo.ie/)).
3. **Run the Apps:**
   * Launch **`JonsboLiveDashboard.exe`** to start driving all 4 displays in the background.
   * Launch **`JonsboThemeDesigner.exe`** to customize layouts, colors, brightness, and export Stream Deck `.bat` shortcuts.
4. **Storage Location:** Themes, custom backgrounds, and exported `.bat` files are stored in `%USERPROFILE%\Documents\JonsboCustom` (existing `C:\JonsboCustom` folders from `v1.0` continue working automatically).

---

## Credits & Acknowledgments

* **Fan LCD USB Protocol (`43a8:0e61`):** Based on the reverse-engineered `jonsbo_fan_lib` by [purplebrain23](https://github.com/purplebrain23/jonsbo-tf3-linux-driver) (`jonsbo-tf3-linux-driver`, MIT License), adapted and ported to Windows with `pyusb` & `libusb`.
* **Pump LCD Protocol (`480x640`):** Inspired by the community [turing-smart-screen-python](https://github.com/mathoudebine/turing-smart-screen-python) serial/USB protocol.
* **Windows USB Driver Note:** The `libusb` runtime is bundled inside `JonsboLiveDashboard.exe`. On Windows, the Jonsbo USB display interfaces must use a **WinUSB** driver (via the official Jonsbo software/driver or [Zadig](https://zadig.akeo.ie/)).

---

(c) 2026 **Customparts57**