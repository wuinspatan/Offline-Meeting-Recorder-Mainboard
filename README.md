# Offline Meeting Recorder – Main Board

**ESP32-P4 main board · Rev 1.3 · KiCad 10 · 4-layer**

The main board of the **Offline Meeting Recorder** (AriHelder AHDELI104): a battery-powered tabletop recorder that captures a meeting on **six time-aligned MEMS microphones** and stores every microphone as its own channel on a USB flash stick. It has **no radio of any kind**: recordings leave the device only on the flash stick.

This board carries the processor, memory, microphone array, real-time clock, display connector and user buttons. Charging, battery protection, the 3.3 V and 5 V supplies, and the USB-C / USB-A connectors are on the separate **Power Board**, which plugs into this board through a 2 × 10 header.

![Main board – top](FONT.png)

| Bottom | Side |
|---|---|
| ![Main board – bottom](BACK.png) | ![Main board – side](SIDE.png) |

---

## Key features

- **Espressif ESP32-P4NRW32X**: dual-core RISC-V up to 400 MHz, 32 MB in-package PSRAM used as the audio write buffer
- **Six I²S MEMS microphones** (MSM261S4030H0R, prototype choice) on a ring around the board, three stereo pairs sharing one bit clock and word select
- **16 MB SPI flash** (W25Q128JV) for firmware
- **Real-time clock** PCF85063A with a 32.768 kHz crystal and a **CR2032 backup cell**, so recordings carry the correct start time with no network
- **40 MHz** 10 ppm oscillator for the ESP32-P4
- **1.47″ 172 × 320 colour LCD** (ST7789V3) on an 8-pin 0.5 mm FPC, with a P-MOSFET backlight switch
- **Five buttons**: BOOT, RST, POWER, REC/STOP and PAUSE
- **TLV62569 buck converter** on board for the ESP32-P4 core rail (VDD_HP 1.1 V)
- Hexagonal outline, **86.6 × 100 mm**

---

## Board specifications

| Item | Value |
|---|---|
| Outline | Hexagon, 86.6 × 100 mm |
| Layers | 4 (F.Cu / In1.Cu / In2.Cu / B.Cu) |
| Thickness | ≈ 1.6 mm (0.1 mm prepreg / 1.24 mm core / 0.1 mm prepreg, FR4) |
| Copper | 35 µm (1 oz) all layers |
| Via | 0.6 mm diameter / 0.3 mm drill, tented both sides |
| Minimum track / clearance | 0.2 mm / 0.2 mm (0.1 mm inside the ESP32-P4 fan-out) |
| Power tracks | ≥ 0.4 mm (Power net class) |
| Silkscreen text | KiCad stroke font, references 0.8 mm / 0.15 mm stroke |
| Parts | 91 (all SMD except the 2 × 10 header) |
| Design tool | KiCad 10 |

---

## Block overview

```
                 ┌──────────────────────── MAIN BOARD ─────────────────────────┐
  POWER BOARD    │                                                             │
 ┌───────────┐   │   VOUT_3V3 ──┬──► ESP32-P4NRW32X (U7) ◄── 40 MHz osc (X1)   │
 │ USB-C     │   │              │        │   │   │                            │
 │ USB-A     │◄─►│ U18 2×10     ├──► TLV62569 (U11) ──► VDD_HP 1.1 V core      │
 │ Charger   │   │ header       ├──► W25Q128 SPI flash (U10)                   │
 │ 18650     │   │              ├──► FB600Ω (L6) ──► VDD_MIC ──► 6 × I²S mics  │
 │ 3V3 / 5V  │   │              ├──► LCD FPC (J1) + backlight switch (Q2)      │
 └───────────┘   │              └──► PCF85063A RTC (U8) ◄── CR2032 (BT2, D2)   │
                 │   I²C (SDA/SCL), USB D+/D−, GPOUT, USB_EN ◄──► U18          │
                 └─────────────────────────────────────────────────────────────┘
```

---

## Connectors and pinouts

### U18: Power Board connector (2 × 10, 2.54 mm, female, bottom side)

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | GND | 2 | GND |
| 3 | DP_ESD (USB-C D+, ESP32-P4 pin 53) | 4 | DN_ESD (USB-C D−, pin 52) |
| 5 | GND | 6 | GND |
| 7 | D+/ESD (USB-A D+, pin 50) | 8 | D−/ESD (USB-A D−, pin 49) |
| 9 | GND | 10 | GND |
| 11 | GND | 12 | **VOUT_3V3** (3.3 V supply in) |
| 13 | SDA (I²C) | 14 | SCL (I²C) |
| 15 | GPIO07 | 16 | GPIO18 |
| 17 | GPOUT (fuel-gauge interrupt) | 18 | USB_EN (USB-A 5 V enable) |
| 19 | GND | 20 | GND |

Port roles: the **USB-C** port uses the ESP32-P4 USB Serial/JTAG controller for charging, flashing and debug logs. The **USB-A** port uses the USB 2.0 High-Speed OTG controller as host for the flash stick.

### J1: LCD (FPC 8-pin, 0.5 mm)

| Pin | Function | Net |
|---|---|---|
| 1 | LEDA (backlight) | LCD_LEDA (switched by Q2 AO3401A, GPIO33) |
| 2 | GND | GND |
| 3 | RESET | GPIO32 |
| 4 | RS (D/C) | GPIO31 |
| 5 | SDA (MOSI) | GPIO29 |
| 6 | SCL (SCK) | GPIO28 |
| 7 | VDD | VOUT_3V3 |
| 8 | CS | GPIO30 |

### Microphone array (I²S)

All six microphones share **WS = GPIO10** and **SCK = GPIO12**. Each data line carries one left/right pair.

| Mic | Ref | Data line | L/R slot |
|---|---|---|---|
| MIC1 | U12 | GPIO11 | Left |
| MIC2 | U15 | GPIO11 | Right |
| MIC3 | U13 | GPIO13 | Left |
| MIC4 | U16 | GPIO13 | Right |
| MIC5 | U14 | GPIO14 | Left |
| MIC6 | U17 | GPIO14 | Right |

### Buttons

| Button | Ref | Signal |
|---|---|---|
| BOOT | SW1 | GPIO35 (strapping, download mode) |
| RST | SW2 | CHIP_PU |
| POWER | SW3 | GPIO04 |
| REC/STOP | SW4 | GPIO05 |
| PAUSE | SW5 | GPIO06 |

### Real-time clock

PCF85063A (U8) on I²C (SDA/SCL), interrupt on GPIO01. It runs from VOUT_3V3, or from the CR2032 (BT2) through the BAT54C diode (D2) when the main supply is off.

---

## Power rails on this board

| Rail | Source | Feeds |
|---|---|---|
| VOUT_3V3 | Power Board (TPS63020 buck-boost) via U18 pin 12 | ESP32-P4 I/O, flash, LCD, RTC |
| VDD_HP 1.1 V | TLV62569 buck (U11, 2.2 µH) | ESP32-P4 core |
| VDD_MIC | VOUT_3V3 through ferrite bead L6 (600 Ω) | Microphones |
| VDD_RTC | VOUT_3V3 or CR2032 via BAT54C | PCF85063A |

---

## Bill of materials (summary)

| Qty | Ref | Value | Package |
|---|---|---|---|
| 1 | U7 | ESP32-P4NRW32X | QFN (ESP32-P4) |
| 1 | U10 | W25Q128JVSIQ (16 MB SPI flash) | SOIC-8 |
| 1 | U11 | TLV62569DBVR (buck) | SOT-23-5 |
| 1 | U8 | PCF85063ATL (RTC) | DFN-10 |
| 6 | U12–U17 | MSM261S4030H0R (I²S MEMS mic) | 4 × 3 mm |
| 1 | X1 | 40 MHz oscillator, 10 ppm | 3.2 × 2.5 mm |
| 1 | X2 | 32.768 kHz crystal | FC-135R |
| 1 | J1 | FPC 0.5 mm 8-pin | SMD |
| 1 | U18 | 2 × 10 female header, 2.54 mm | THT |
| 1 | BT2 | CR2032 holder (Keystone 3034) | SMD |
| 1 | Q2 | AO3401A P-MOSFET | SOT-23 |
| 1 | D2 | BAT54C | SOT-23 |
| 5 | SW1–SW5 | Tactile switch 5.1 × 5.1 mm | SMD |
| 1 | L5 | 2.2 µH | 2520 |
| 1 | L6 | Ferrite bead 600 Ω | 0603 |
| 48 | C | 22 pF – 22 µF | 0402 / 0603 / 0805 |
| 19 | R | 0 Ω – 120 kΩ | 0603 |

The full BOM can be exported from the schematic with **Tools → Generate Bill of Materials**.

---

## Repository contents

| File | Description |
|---|---|
| `Offline Meeting Recorder_Main_Board.kicad_pro` | KiCad project (net classes, board setup) |
| `Offline Meeting Recorder_Main_Board.kicad_sch` | Schematic |
| `Offline Meeting Recorder_Main_Board.kicad_pcb` | PCB layout |
| `Offline Meeting Recorder_Main_Board.kicad_dru` | Custom design rules (ESP32-P4 fan-out, power width, USB pair skew) |
| `sym-lib-table`, `fp-lib-table` | Project library tables |
| `FONT.png`, `BACK.png`, `SIDE.png` | 3D renders |
| `backup/` | Earlier versions of the board before each round of fixes |

> **Libraries:** the project tables point to a local ESP32-P4 library and the `easyeda2kicad` library. Footprints are embedded in the PCB, so the board opens without them. To edit symbols or update footprints, install those libraries and fix the paths in **Preferences → Manage Symbol/Footprint Libraries**.

---

## How to open and build

1. Install **KiCad 10**.
2. Clone the repository and open `Offline Meeting Recorder_Main_Board.kicad_pro`.
3. In the PCB editor, press **B** to refill zones, then run **Inspect → Design Rules Checker**.
4. Generate fabrication files with **File → Fabrication Outputs**: Gerbers and drill files for all 4 copper layers, mask, paste, silkscreen and Edge.Cuts.
5. Order as a **4-layer, 1.6 mm** board. Pick a stackup close to the one in **Board Setup → Physical Stackup** (thin prepreg next to the outer layers).

---

## Design status and known items

This is a **prototype revision**. Open points before production:

- **DRC:** the remaining errors are 0.2 mm power tracks on VOUT_3V3 / VDD_HP1.1V (rule asks for 0.4 mm) and a few tight spacings around the ESP32-P4 (XTAL pair, DSI_REXT, GPIO07/SCL, ESP_VBAT). Run DRC to see the current list.
- **In1 layer:** In1 is a GND pour but also carries some signal tracks (I²C, flash, mic supply). If audio noise or EMC tests show problems, move these off In1 first to restore a solid ground under the ESP32-P4 and microphones.
- **Microphone SNR:** the MSM261S4030H0R is typ. 61 dB SNR. The product requirement is ≥ 65 dB(A), so the production microphone is still to be selected.
- **Microphone supply:** the mics run from 3.3 V through a ferrite bead. The requirements call for a dedicated low-noise 1.8 V microphone rail on the 1.8 V I/O bank; confirm before the next revision.
- **I²S alignment:** one I²S master and two slaves share BCLK/WS. Bench-test that the six channels stay sample-aligned over a full 8 h recording.
- **ESP32-P4 datasheet** used for the pinout is pre-release v0.7; recheck pin tables against the final release.

---

## Related

- **Power Board**: charger (BQ25606), battery protection (DW01A + FS8205A), fuel gauge (BQ27441), 3.3 V buck-boost (TPS63020), 5 V boost (TPS61023), USB-C and USB-A ports. Separate KiCad project.
- **Product Requirements Specification**: AriHelder AHDELI104 Offline Meeting Recorder PRS, Rev 0.2.

---

## Revision history

| Rev | Date | Changes |
|---|---|---|
| 1.3 | 2026-12 | Split from the combined design into separate Main and Power boards. New silkscreen (labels, title, warnings). Fixed broken VOUT_3V3 and VDDO_PSRAM connections. Board outline repaired. Stitching vias moved inside the edge clearance. Design rules updated. |
