# ESP32-H2 Supermini KiCad Library

[![KiCad](https://img.shields.io/badge/KiCad-8.0%2B-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

KiCad 8.0+ schematic symbol, PCB footprint, and 3D STEP model for the **ESP32-H2 Supermini** development board.

The ESP32-H2 Supermini is a compact wireless board built around the Espressif **ESP32-H2** 32-bit RISC-V SoC with Bluetooth 5.2 (LE) and IEEE 802.15.4 radio support (Thread, Zigbee, and Matter).

![ESP32-H2 Supermini Module](resources/0d1f210029fd1da4822f4db8de7f80b6fb9caa32_2_572x500.jpeg)

## Table of Contents

- [Repository Inventory](#repository-inventory)
- [Prerequisites](#prerequisites)
- [Importing into KiCad](#importing-into-kicad)
- [Pinout Reference (Verified from Symbol & Footprint)](#pinout-reference-verified-from-symbol--footprint)
- [Footprint & Mechanical Summary](#footprint--mechanical-summary)
- [Hardware & PCB Integration Notes](#hardware--pcb-integration-notes)
- [Screenshots & Reference Images](#screenshots--reference-images)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Repository Inventory

| Path | Format / Details | Purpose |
| :--- | :--- | :--- |
| [`ESP32H2-Supermini.kicad_sym`](ESP32H2-Supermini.kicad_sym) | KiCad 8.0 symbol library (`version 20231120`) | 24-pin schematic symbol (`Value: ESP32-H2-SUPERMINI`) |
| [`ESP32H2-Supermini.kicad_mod`](ESP32H2-Supermini.kicad_mod) | KiCad 8.0 footprint (`version 20240108`) | 24-pad through-hole footprint (`ESP32H2-Supermini`) |
| [`ESP32 H2 Supermini.step`](ESP32%20H2%20Supermini.step) | ISO 10303-21 STEP AP242 3D model (~12 MB) | Mechanical 3D model for KiCad 3D Viewer & enclosure design |
| [`resources/`](resources/) | Reference images & KiCad screenshots | Module photos, symbol editor screenshot, and example PCB preview |
| [`SECURITY.md`](SECURITY.md) | Markdown | Responsible vulnerability & safety reporting policy |
| [`LICENSE`](LICENSE) | MIT License | Repository license |

## Prerequisites

- **KiCad 8.0 or newer** (both `.kicad_sym` and `.kicad_mod` were generated with KiCad 8.0).
- Official Espressif datasheet for electrical ratings and GPIO multiplexing: [ESP32-H2 Datasheet (PDF)](https://www.espressif.com/sites/default/files/documentation/esp32-h2_datasheet_en.pdf).

## Importing into KiCad

### 1. Clone or Download the Repository

```bash
git clone https://github.com/Zektopic/esp32-h2-supermini-kicad.git
```

### 2. Add the Schematic Symbol Library

1. Open KiCad and go to **Preferences → Manage Symbol Libraries**.
2. Choose the **Global Libraries** or **Project Specific Libraries** tab.
3. Click the folder icon (**Add existing library to table**) and select `ESP32H2-Supermini.kicad_sym`.
4. Click **OK**.

> **Note:** Inside `ESP32H2-Supermini.kicad_sym`, the symbol's internal identifier is currently `ESP32-S3-MINI-1` with its displayed `Value` set to `ESP32-H2-SUPERMINI`. Search for `ESP32-H2-SUPERMINI` or `ESP32-S3-MINI-1` in the Symbol Chooser.

### 3. Add the PCB Footprint Library

KiCad requires `.kicad_mod` files to reside inside a folder ending in `.pretty`:

1. Create a folder named `ESP32H2-Supermini.pretty` (for example, inside your KiCad project directory).
2. Copy `ESP32H2-Supermini.kicad_mod` into `ESP32H2-Supermini.pretty/`.
3. In KiCad, go to **Preferences → Manage Footprint Libraries**.
4. Click the folder icon (**Add existing library to table**) and select the `ESP32H2-Supermini.pretty` directory.
5. Click **OK**.
6. In the Schematic Editor, open the placed symbol's **Properties** and assign its **Footprint** field to `ESP32H2-Supermini:ESP32H2-Supermini` (the symbol's default placeholder is `RF_Module:ESP32-H2-SUPERMINI`).

### 4. Attach the 3D STEP Model (Optional)

The `.kicad_mod` file does not embed a hardcoded path to the 3D model so it remains portable across machines:

1. Open `ESP32H2-Supermini` in the **Footprint Editor** (or open Footprint Properties in the PCB Editor).
2. Go to the **3D Models** tab and click **Add**.
3. Select `ESP32 H2 Supermini.step` and adjust offset/rotation to align with the pads and silkscreen outline.

## Pinout Reference (Verified from Symbol & Footprint)

The table below reflects the exact 24 pins defined in `ESP32H2-Supermini.kicad_sym` and their corresponding pads in `ESP32H2-Supermini.kicad_mod`:

| Pin | Symbol Name | Alternate | Symbol Pin Type | Pad Shape & Drill (mm) | Location on Footprint |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `IO9` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Left header |
| 2 | `IO10` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Left header |
| 3 | `IO11` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Left header |
| 4 | `IO12` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Left header |
| 5 | `IO13` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Left header |
| 6 | `IO14` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Left header |
| 7 | `3V3` | — | Power Input | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Left header |
| 8 | `GND` | — | Power Output* | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Left header |
| 9 | `5V` | — | Power Input | RoundRect thru-hole, 3.0 × 1.7, Ø 1.0 | Left header |
| 10 | `IO22` | — | Bidirectional | Circle thru-hole, 1.2 × 1.2, Ø 0.8 | Interior pad |
| 11 | `IO8` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Right header |
| 12 | `IO5` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Right header |
| 13 | `IO4` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Right header |
| 14 | `IO3` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Right header |
| 15 | `IO2` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Right header |
| 16 | `IO1` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Right header |
| 17 | `IO0` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Right header |
| 18 | `IO23` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Right header |
| 19 | `IO24` | — | Bidirectional | Oval thru-hole, 3.0 × 1.5, Ø 1.0 | Right header |
| 20 | `IO25` | — | Bidirectional | Circle thru-hole, 1.2 × 1.2, Ø 0.8 | Interior pad |
| 21 | `IO27` | — | Bidirectional | Circle thru-hole, 1.2 × 1.2, Ø 0.8 | Interior pad |
| 22 | `IO26` | — | Bidirectional | Circle thru-hole, 1.2 × 1.2, Ø 0.8 | Interior pad |
| 23 | `B+` | `IO19` | Bidirectional | Circle thru-hole, 2.0 × 2.0, Ø 1.5 | Battery / inner pad |
| 24 | `B-` | `IO20` | Bidirectional | Circle thru-hole, 2.0 × 2.0, Ø 1.5 | Battery / inner pad |

\* *See [KiCad ERC Note](#hardware--pcb-integration-notes) regarding Pin 8 (`GND`) electrical type.*

GPIO pins on the ESP32-H2 support peripheral multiplexing (ADC, UART, SPI, I2C, PWM, JTAG) configured in firmware. Refer to the [ESP32-H2 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-h2_datasheet_en.pdf) and your specific board vendor's pinout diagram for strapping pins and alternate functions.

## Footprint & Mechanical Summary

Directly verified from `ESP32H2-Supermini.kicad_mod`:

- **Silkscreen body outline (`F.SilkS`)**: 17.0 mm × 24.0 mm (`(-8, -25)` to `(9, -1)` mm).
- **Outer header pitch**: 2.54 mm (0.1 in), 9 pins per side (Pins 1–9 left, Pins 11–19 right).
- **Outer header row spacing**: ~15.34 mm (`x = -7.15 mm` to `x = 8.188 mm`).
- **Inner pads**: 4 × 0.8 mm drill pads (`IO22`, `IO25`, `IO26`, `IO27`) and 2 × 1.5 mm drill pads (`B+`, `B-`).
- **Teardrops**: Enabled on pads 1–22.

## Hardware & PCB Integration Notes

- **Verify before fabrication**: Third-party ESP32-H2 Supermini boards can vary slightly in pinout, inner pad positions, and USB/antenna placement. Always print a 1:1 paper check and verify continuity/pinout against your physical module before ordering PCBs.
- **Voltage & power safety**:
  - ESP32-H2 logic and `3V3` rail are **3.3 V only** — applying 5 V to `3V3` or any GPIO will permanently damage the SoC.
  - Only supply 5 V to the `5V` pin (Pin 9) if your board includes an onboard 5 V-to-3.3 V regulator.
  - Avoid simultaneously powering the board via USB and an external power source or battery (`B+`/`B-`) unless your carrier board provides proper diode OR-ing / battery charging protection.
- **RF antenna keep-out**: Keep ground planes, copper traces, and metal enclosures clear of the onboard 2.4 GHz antenna region to avoid detuning BLE / Zigbee / Thread performance.
- **KiCad ERC note**: Pin 8 (`GND`) in `ESP32H2-Supermini.kicad_sym` is currently defined as `power_out`. If KiCad's Electrical Rules Checker (ERC) reports a conflict with another `power_out` ground symbol, verify your ground net connections or adjust the pin type to `power_in` in your project's local copy.

## Screenshots & Reference Images

### KiCad Symbol Editor

![KiCad Symbol Editor Screenshot](resources/Screenshot%20from%202025-02-26%2022-04-52.png)

### Example PCB Integration (Zigbee Universal Sensor)

![Zigbee Universal Sensor in KiCad](resources/zigbee-universal-sensor-kicad.png)

### ESP32-H2 Supermini Board Reference

![ESP32-H2 Supermini Board Reference](resources/S6361424269644a4ab50544fc9f406a78m.jpg_960x960q75.jpg_.avif)

## Security

See [`SECURITY.md`](SECURITY.md) for supported versions and private vulnerability reporting. Do not open public issues for security vulnerabilities.

## Contributing

Issues and pull requests are welcome. When proposing changes to the KiCad symbol, footprint, or 3D model, please note which board revision and KiCad version you verified them against, and avoid committing KiCad backup/lock files or secrets.

## License

This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE) for details.
