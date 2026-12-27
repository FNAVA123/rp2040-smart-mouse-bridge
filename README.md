<div align="center">

# RP2040 Smart Mouse Bridge

**Compact 52 × 30 mm 4-Layer Dual USB-C HID Interceptor & Smart Mouse Assistant — RP2040 Native USB + PIO-USB Host, Dual ESD Protection & JLCPCB Turnkey Ready**

[![KiCad](https://img.shields.io/badge/KiCad-10.0-314CB0?style=flat-square&logo=kicad&logoColor=white)](rp2040_smart_mouse_bridge.kicad_pcb)
[![MCU](https://img.shields.io/badge/MCU-RP2040%20Dual--Core-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white)](#hardware-specifications)
[![Stackup](https://img.shields.io/badge/PCB-4--Layer%20JLC04161H--7628-C62828?style=flat-square)](#4-layer-stackup--pcb-layout)
[![Assembly](https://img.shields.io/badge/SMT-100%25%20Single--Sided%20Top-2EA44F?style=flat-square)](jlcpcb/)
[![DRC](https://img.shields.io/badge/DRC%20%2F%20ERC-0%20Errors%20%7C%200%20Unconnected-2EA44F?style=flat-square)](reports/drc_report.txt)
[![Via-in-Pad](https://img.shields.io/badge/Non--EPAD%20Via--in--Pad-0%20(Standard%20DFM)-2EA44F?style=flat-square)](reports/drc_report.txt)

[3D Assembly](#3d-workbench-integration) · [PCB & Layers](#4-layer-stackup--pcb-layout) · [BOM & Specs](#hardware-specifications) · [Pinout](#pinout--usb-c-port-roles) · [JLCPCB Manufacturing](#manufacturing--assembly-jlcpcb) · [Verification](#design-verification)

---

![RP2040 Smart Mouse Bridge real 3D CAD macro render](docs/hero_macro.jpg)

</div>

> **Status:** Rev 5.0 design complete & KiCad 10 DRC/ERC verified (`0` errors, `0` unconnected, `0` schematic parity, `0` ERC violations). All 3D visuals are real CAD renders generated from the native KiCad 10 `.glb` export in Blender Cycles (Metal GPU).

---

## Overview

The **RP2040 Smart Mouse Bridge** is a compact, 4-layer open-source hardware USB HID bridge (**52.0 × 30.0 mm**) designed to sit inline between a USB mouse and a host PC for real-time smart mouse processing (custom DPI curves, gesture macros, accessibility smoothing, and hardware HID filtering) powered by the dual-core **RP2040**:

- **Upstream Port (`J1` — PC: Power + Data):** USB-C 16-pin receptacle wired to the RP2040's native USB 1.1 Full-Speed PHY (`USB_DP`/`USB_DM`), featuring `5.1 kΩ` `CC1/CC2` sink pull-downs, a **500 mA resettable PTC polyfuse (`F1`)**, **`USBLC6-2SC6` ESD array (`U2`)**, and an **`AP2112K-3.3` 600 mA LDO (`U4`)**.
- **Downstream Port (`J2` — Mouse: Data-Only):** Dedicated USB-C data-only port (`D+`/`D-` + `GND`, `VBUS` intentionally isolated/NC) driven by **Pico-PIO-USB Host** on consecutive `GPIO16`/`GPIO17`, protected by a second **`USBLC6-2SC6` ESD array (`U3`)**, `27 Ω` series impedance-matching resistors, and `15 kΩ` host pull-downs.
- **Precision Clock & Storage:** RP2040-recommended **Abracon `ABM8-272-T3` 12.000 MHz** quartz crystal ($C_L = 10\text{ pF}$, `1 kΩ` `XOUT` damping, `15 pF` C0G load caps) + **Winbond `W25Q16JVSS` 16 Mbit (2 MB)** QSPI NOR flash.
- **Status & Serviceability:** Emerald green `PWR` LED (`D1` on `+3V3`), blue `CONN` LED (`D2` on `GPIO25` for mouse enumeration), and low-profile `BOOTSEL` (`SW1`) + `RST` (`SW2`) tactile switches.
- **JLCPCB Cost & DFM Optimized:** 100% single-sided Top SMT assembly (**17 JLCPCB Basic** part types / only **2 Extended**: `RP2040` and `ABM8-272-T3`), `0` non-EPAD Via-in-Pad, and `0.50 mm` high-current power rails.

---

## 3D Workbench Integration

Real 3D CAD renders built directly from the native KiCad 10 `.glb` export (including real copper tracks, zones, pads, silkscreen, and both USB-C 3D STEP receptacles) in Blender Cycles (Metal GPU):

| Inline PC ↔ Bridge ↔ Mouse Bench Setup | Low-Angle Detail (RP2040, Crystal, Flash & USB-C) |
| :---: | :---: |
| [![Full desk setup showing PC cable, RP2040 Bridge, and ergonomic mouse](docs/desk_setup.jpg)](docs/desk_setup.jpg) | [![Close-up angle of RP2040 QFN-56, 12 MHz crystal, Flash, and USB-C](docs/detail_angle.jpg)](docs/detail_angle.jpg) |

| Native KiCad 10 Isometric 3D View | Native KiCad 10 Top & Bottom 3D Views |
| :---: | :---: |
| [![KiCad 10 3D Isometric View](docs/renders/pcb_3d_iso_rev5.png)](docs/renders/pcb_3d_iso_rev5.png) | [![KiCad 10 3D Top View](docs/renders/pcb_3d_top_rev5.png)](docs/renders/pcb_3d_top_rev5.png) |

---

## 4-Layer Stackup & PCB Layout

Engineered for the standard **JLCPCB `JLC04161H-7628` 1.6 mm** 4-layer stackup (`SIG – GND – PWR – GND`) with **Crimson Red solder mask, Red FR4 dielectric, White silkscreen, and ENIG finish**, routed on a **`0.025 mm` (`0.98 mil`)** precision grid:

- **L1 (`F.Cu`)**: All 41 SMT components, pre-routed `90 Ω` USB differential pairs, guarded 12 MHz crystal, **`0.50 mm` high-current `VBUS` / `+5V` / `+3V3` rails**, local top power polygon pours, and dedicated standoff GND vias (`0` non-EPAD Via-in-Pad).
- **L2 (`In1.Cu`)**: **100% solid unbroken `GND` reference plane** (`0` signal cuts) `0.21 mm` directly beneath `F.Cu` for continuous return paths under both USB differential pairs and the 12 MHz crystal.
- **L3 (`In2.Cu`)**: Solid `+3V3` internal power plane with cleanly isolated `+5V` and `+1V1` core islands.
- **L4 (`B.Cu`)**: Clean component-free `GND` copper pour with minimal short jumpers, **symmetric GND stitching vias** placed after all traces and pours, and a clean unmarked back (`0` back silkscreen clutter).

| `L1 · F.Cu` | `L2 · In1.Cu (Solid GND)` | `L3 · In2.Cu (+3V3 / +5V / +1V1)` | `L4 · B.Cu` |
| :---: | :---: | :---: | :---: |
| [![F.Cu](docs/renders/rev5_L1_fcu.svg.png)](docs/renders/rev5_L1_fcu.svg.png) | [![In1.Cu](docs/renders/rev5_L2_gnd.svg.png)](docs/renders/rev5_L2_gnd.svg.png) | [![In2.Cu](docs/renders/rev5_L3_pwr.svg.png)](docs/renders/rev5_L3_pwr.svg.png) | [![B.Cu](docs/renders/rev5_L4_bcu.svg.png)](docs/renders/rev5_L4_bcu.svg.png) |

---

## Hardware Specifications

| Subsystem | Part / Specification | Designator | Package | LCSC | JLCPCB Class |
| :--- | :--- | :---: | :--- | :---: | :---: |
| **MCU** | Raspberry Pi `RP2040` (Dual Cortex-M0+, 133 MHz) | `U1` | QFN-56 (7×7 mm) | `C2040` | Extended |
| **QSPI Flash** | Winbond `W25Q16JVSS` (16 Mbit / 2 MB) | `U5` | SOIC-8 | `C179173` | Basic |
| **Crystal** | Abracon `ABM8-272-T3` (12.000 MHz, ±30 ppm, 10 pF) | `Y1` | SMD 3225 | `C2847353` | Extended |
| **3.3 V LDO** | Diodes Inc. `AP2112K-3.3` (600 mA LDO) | `U4` | SOT-23-5 | `C51118` | Basic |
| **USB ESD** | ST `USBLC6-2SC6` (±15 kV, 3.5 pF ultra-low cap) | `U2`, `U3` | SOT-23-6 | `C7519` | Basic |
| **USB-C Ports** | HRO `TYPE-C-31-M-12` (16-pin USB 2.0) | `J1`, `J2` | USB-C SMD/THT | `C165948` | Basic |
| **Protection** | 500 mA Hold / 1 A Trip Resettable PTC Polyfuse | `F1` | 0805 | `C369159` | Basic |
| **Switches** | Low-profile SMD Tactile (`BOOTSEL` & `RST`) | `SW1`, `SW2` | 4.5×3.4 mm | `C318884` | Basic |
| **LEDs** | Emerald Green `PWR` (`D1`) · Blue `CONN` (`D2`) | `D1`, `D2` | 0603 | `C72043` / `C72041` | Basic |

---

## Pinout & USB-C Port Roles

### RP2040 Signal Mapping (`U1`)

| RP2040 Pin | Signal | Function |
| :---: | :--- | :--- |
| `47` / `46` | `USB_DP` / `USB_DM` | Native USB 1.1 Device → `J1` (PC Upstream via `27 Ω` + `U2`) |
| `27` / `28` | `GPIO16` / `GPIO17` | **Pico-PIO-USB Host** → `J2` (Mouse Downstream via `27 Ω` + `15 kΩ` PD + `U3`) |
| `20` / `21` | `XIN` / `XOUT` | 12 MHz `ABM8-272-T3` crystal (`1 kΩ` series damping + `15 pF` C0G load caps) |
| `51–56` | `QSPI_SD0..3`, `SCLK`, `SS` | External `W25Q16JVSS` Flash + `SW1 BOOTSEL` (`1 kΩ`) |
| `26` | `RUN` | Hardware Reset (`10 kΩ` pull-up + `SW2 RST`) |
| `37` | `GPIO25` | Blue `CONN` status LED (`D2`, `1 kΩ`) — illuminates when mouse enumerates |
| `19` | `TESTEN` | Tied directly to `GND` (per RP2040 datasheet) |

### USB-C Port Comparison (`J1` vs `J2`)

| Signal | `J1` — Upstream (PC) | `J2` — Downstream (Mouse) |
| :--- | :--- | :--- |
| **Role** | USB Device (UFP) — **Power + Data** | USB Host (PIO-USB) — **Data-Only** |
| **`VBUS`** | `5 V` Input → `F1 (500 mA)` → `U4 (3.3 V)` | **Isolated / NC** (no power sourced or sunk) |
| **`CC1 / CC2`** | `5.1 kΩ` pull-downs (`R1`, `R2`) | **NC** |
| **`D+ / D-`** | `U2` ESD → `27 Ω` → `RP2040 USB_DP/DM` | `U3` ESD → `15 kΩ` Host PD + `27 Ω` → `GPIO16/17` |

> **Note on `J2` (Data-Only):** Self-powered / battery / wireless-dongle mice connect directly. If you plan to power a wired bus-powered mouse directly from this board in a future revision, bridge `+5V` (post-PTC) to `J2 VBUS`.

---

## Manufacturing & Assembly (JLCPCB)

All fabrication and turnkey PCBA files are pre-exported in [`jlcpcb/`](jlcpcb/):

| File | Purpose |
| :--- | :--- |
| [`jlcpcb/rp2040_smart_mouse_bridge_gerbers_4layer.zip`](jlcpcb/rp2040_smart_mouse_bridge_gerbers_4layer.zip) | Complete 4-layer Gerbers + Excellon drills |
| [`jlcpcb/rp2040_smart_mouse_bridge_bom.csv`](jlcpcb/rp2040_smart_mouse_bridge_bom.csv) | JLCPCB BOM with LCSC part numbers (`17` Basic / `2` Extended) |
| [`jlcpcb/rp2040_smart_mouse_bridge_cpl.csv`](jlcpcb/rp2040_smart_mouse_bridge_cpl.csv) | Pick-and-Place CPL (Top side only) |
| [`jlcpcb/rp2040_smart_mouse_bridge_4layer.step`](jlcpcb/rp2040_smart_mouse_bridge_4layer.step) | 3D mechanical STEP model (with native USB-C receptacles) |

**Recommended JLCPCB Order Settings:**
- **Layers:** `4` · **Dimensions:** `52.0 × 30.0 mm` · **Thickness:** `1.6 mm`
- **Stackup:** `JLC04161H-7628` (1 oz outer / 0.5 oz inner)
- **Solder Mask:** `Red` · **Silkscreen:** `White` · **Surface Finish:** `ENIG` (or `LeadFree HASL`)
- **SMT Assembly:** **Top Side Only (Economic PCBA)** — all 41 parts on `F.Cu`

---

## Design Verification

Verified with **KiCad 10 CLI** (`--refill-zones --schematic-parity --severity-all`):

| Verification Gate | Result | Report |
| :--- | :---: | :--- |
| **Schematic ERC** | **0 Violations** | [`reports/erc_report.txt`](reports/erc_report.txt) |
| **PCB DRC Errors** | **0 Errors** | [`reports/drc_report.txt`](reports/drc_report.txt) |
| **Unconnected Pads** | **0** | [`reports/drc_report.txt`](reports/drc_report.txt) |
| **Schematic ↔ PCB Parity** | **0 Mismatches** | [`reports/drc_report.txt`](reports/drc_report.txt) |
| **Non-EPAD Via-in-Pad** | **0 (Standard DFM)** | Verified across all 41 footprints |
| **Precision Grid** | **0.025 mm (`0.98 mil`)** | Verified across tracks & vias |

> The 4 remaining DRC warnings are standard `silk_edge_clearance` lines from the official USB-C edge-mount footprint (`J1`/`J2`), which JLCPCB automatically clips cleanly at the board edge.

---

## Repository Structure

```text
rp2040-smart-mouse-bridge/
├── rp2040_smart_mouse_bridge.kicad_pro     # KiCad 10 project & JLCPCB rules
├── rp2040_smart_mouse_bridge.kicad_sch     # Complete orthogonal schematic (0 ERC)
├── rp2040_smart_mouse_bridge.kicad_pcb     # 4-layer Rev 5.0 PCB (0 DRC errors)
├── rp2040_smart_mouse_bridge.kicad_dru     # Custom JLCPCB design rules
├── stage1_unconnected_review.kicad_sch     # Unconnected BOM review schematic
├── jlcpcb/                                 # Turnkey Gerbers ZIP, BOM, CPL & STEP
├── reports/                                # KiCad 10 DRC & ERC reports (JSON + TXT)
├── docs/                                   # Blender 3D CAD renders, 2D layers & Datasheet
└── README.md
```
