# RP2040 Smart Mouse Bridge — Hardware Datasheet

> **Documento Técnico de Ingeniería** | **Revisión:** `Rev 1.0` | **Fecha:** `2026-12-24`  
> **Fabricación Objetivo:** `JLCPCB 2 Capas Estándar (FR-4 1.6 mm, 1 oz Cu, Ensamble SMT 1 Cara)`  
> **Estado de Verificación (KiCad 10.0.9):** `ERC: 0 violaciones` · `DRC: 0 errores` · `Unconnected: 0` · `Paridad Esquemático-PCB: 0`

---

## 1. Descripción General del Sistema

El **RP2040 Smart Mouse Bridge** es un puente USB HID compacto de **58.0 × 32.0 mm** diseñado para intercalar procesamiento inteligente basado en **RP2040** entre un mouse USB y una computadora anfitriona (PC).

- **Puerto Upstream (`J1` — PC, Datos + Energía):** Interfaz USB-C conectada al controlador nativo USB 1.1 Full-Speed del RP2040 (`USB_DP`/`USB_DM`), recibiendo alimentación de `5 V VBUS` mediante resistencias `CC1/CC2` de `5.1 kΩ`, fusible rearmable PTC de `500 mA`, protección ESD `USBLC6-2SC6` y regulador LDO `AP2112K-3.3` (`3.3 V / 600 mA`).
- **Puerto Downstream (`J2` — Mouse, Solo Datos):** Interfaz USB-C dedicada exclusivamente a datos (`GND` + par diferencial `D+`/`D-` vía **Pico-PIO-USB Host** en `GPIO16`/`GPIO17`), protegida con `USBLC6-2SC6`, resistencias serie de `27 Ω` y pull-downs de host USB de `15 kΩ`.
- **Reloj de Precisión:** Cristal de cuarzo `12.000 MHz` **Abracon ABM8-272-T3** ($C_L = 10\text{ pF}$, recomendado en *Hardware Design with RP2040*), con resistencia de amortiguamiento serie de `1 kΩ` en `XOUT` y capacitores de carga C0G de `15 pF`.
- **Indicadores Visuales y Servicio:** LED Verde `PWR` (`D1`, energizado a `3.3 V`), LED Azul `CONN` (`D2`, controlado por `GPIO25` al enumerar un dispositivo en `J2`), más pulsadores táctiles `BOOTSEL` (`SW1`) y `RESET` (`SW2`).

> [!IMPORTANT]
> **Nota de Ingeniería sobre `J2` (Puerto Mouse — Solo Datos):**  
> Cumpliendo estrictamente tu especificación (*"un USB-C para datos y energía y otro solo datos"*), los pines `VBUS` (`A4/A9/B4/B9`), `CC1/CC2` y `SBU1/SBU2` de `J2` **no están conectados a ninguna fuente de potencia** (solo `D+`, `D-` y `GND` de referencia de señal, con protección ESD clampeada internamente a `+3V3` sin inyectar voltaje hacia `J2`).  
> - **Mouse inalámbrico con dongle/batería propia o autoalimentado:** Funciona directamente.  
> - **Mouse cableado estándar alimentado por bus (bus-powered):** Requerirá `5 V` externos o habilitar una pista/jumper de `VBUS` hacia `J2` en una `Rev 1.1` si deseas alimentarlo desde esta misma placa.

---

## 2. Arquitectura y Diagrama de Bloques

```mermaid
flowchart LR
    PC["PC Host (USB-C)<br/>Datos + 5V VBUS"] --> J1["J1: USB-C 16P<br/>CC1/CC2 = 5.1k"]
    J1 -->|"5V VBUS"| F1["F1: PTC 500mA"]
    F1 --> LDO["U4: AP2112K-3.3<br/>5V -> 3.3V (600mA)"]
    LDO --> LED1["D1: LED Verde PWR<br/>(1k a +3V3)"]
    LDO --> MCU["U1: RP2040<br/>Cortex-M0+ Dual<br/>LDO Interno 1.1V"]
    J1 <-->|"Par Dif. 90 Ohm"| ESD1["U2: USBLC6-2SC6<br/>ESD 3.5pF"]
    ESD1 <-->|"27R Serie"| MCU
    XTAL["Y1: ABM8-272-T3<br/>12 MHz + 1k + 15pF"] --> MCU
    FLASH["U5: W25Q16JVSS<br/>16 Mbit QSPI Flash"] <-->|"Bus QSPI 6 líneas"| MCU
    BTN["SW1 BOOTSEL / SW2 RST"] --> MCU
    MCU -->|"GPIO25 (1k)"| LED2["D2: LED Azul CONN<br/>(Mouse Detectado)"]
    MCU <-->|"GPIO16/17 PIO-USB<br/>27R + 15k Pull-Down"| ESD2["U3: USBLC6-2SC6<br/>ESD 3.5pF"]
    ESD2 <-->|"Par Dif. 90 Ohm<br/>(Solo Datos + GND)"| J2["J2: USB-C 16P<br/>VBUS NC"]
    J2 <--> MOUSE["Mouse USB HID"]
```

---

## 3. Galería de Verificación Visual (Renders Reales KiCad 10)

````carousel
![Vista 3D Isométrica — PCB 2 Capas JLCPCB](/Users/francisconava/.gemini/antigravity/brain/fae3fd10-424e-4aea-96ff-85ff8ba43332/pcb_3d_iso.png)
<!-- slide -->
![Vista 3D Superior (F.Cu) — Ensamble SMT 1 Sola Cara](/Users/francisconava/.gemini/antigravity/brain/fae3fd10-424e-4aea-96ff-85ff8ba43332/pcb_3d_top.png)
<!-- slide -->
![Vista 3D Inferior (B.Cu) — Plano de Tierra Sólido Ininterrumpido](/Users/francisconava/.gemini/antigravity/brain/fae3fd10-424e-4aea-96ff-85ff8ba43332/pcb_3d_bottom.png)
<!-- slide -->
![Fase 1 — Esquemático con Componentes sin Conectar para Revisión](/Users/francisconava/.gemini/antigravity/brain/fae3fd10-424e-4aea-96ff-85ff8ba43332/stage1_unconnected_review.pdf.png)
<!-- slide -->
![Fase 2 — Esquemático Completo Conectado (0 Violaciones ERC)](/Users/francisconava/.gemini/antigravity/brain/fae3fd10-424e-4aea-96ff-85ff8ba43332/rp2040_smart_mouse_bridge_sch.pdf.png)
<!-- slide -->
![Fase 3A — Pares Diferenciales 90 Ohm y Cristal Pre-enrutados y Bloqueados Previo al Autorouter](/Users/francisconava/.gemini/antigravity/brain/fae3fd10-424e-4aea-96ff-85ff8ba43332/stage3a_diffpairs.pdf.png)
````

> [!NOTE]
> En el render 3D generado por `kicad-cli`, la instalación macOS base de KiCad 10 no incluye el archivo `.step` 3D opcional para el conector `HRO TYPE-C-31-M-12`, por lo que `J1` y `J2` muestran sus pads SMD/THT reales y contornos de serigrafía exactos; todos los demás componentes (`RP2040`, `W25Q16JVSS`, `USBLC6-2SC6`, `AP2112K-3.3`, `ABM8-272-T3`, LEDs, botones y pasivos 0603) se renderizan con su geometría 3D completa.

---

## 4. Especificaciones Eléctricas y Mecánicas

| Parámetro | Mín | Típico | Máx | Unidad | Notas |
|---|---:|---:|---:|---|---|
| Voltaje de Entrada `VBUS` (`J1`) | 4.5 | 5.0 | 5.5 | V | USB-C UFP (`CC1/CC2 = 5.1 kΩ`) |
| Corriente de Protección (`F1`) | — | 500 | 1000 | mA | PTC Rearmable (Hold 500 mA / Trip 1 A) |
| Riel Lógico Principal (`+3V3`) | 3.23 | 3.30 | 3.37 | V | `AP2112K-3.3` (±1.5 %, hasta 600 mA) |
| Riel Core Interno (`+1V1`) | 1.05 | 1.10 | 1.15 | V | LDO interno del RP2040 (`VREG_VOUT`) |
| Frecuencia de Cristal (`Y1`) | — | 12.000 | — | MHz | Abracon `ABM8-272-T3` (±30 ppm, $C_L = 10\text{ pF}$) |
| Protección ESD USB (`U2`, `U3`) | — | ±15 | — | kV | IEC 61000-4-2 contacto/aire ($C_{\text{line}} \approx 3.5\text{ pF}$) |
| Impedancia Diferencial Objetivo | 81 | 90 | 99 | Ω | Par diferencial `0.25 mm` ancho / `0.15 mm` gap |
| Dimensiones Mecánicas PCB | — | 58.0 × 32.0 | — | mm | Esquinas `R = 2.0 mm`, 4 barrenos M2.5 (`Ø 2.7 mm`) |
| Espesor / Stackup PCB | — | 1.6 | — | mm | FR-4 2 capas, `1 oz Cu` (`35 µm`), HASL Lead-Free |

---

## 5. Mapa de Pines y Asignación Funcional

### 5.1 Asignación de Señales del RP2040 (`U1`)

| Pin QFN-56 | Nombre RP2040 | Red en Esquemático | Función en el Sistema |
|---:|---|---|---|
| `47` / `46` | `USB_DP` / `USB_DM` | `USB_PC_MCU_D+` / `USB_PC_MCU_D-` | Bus USB 1.1 nativo hacia PC (`J1`, vía `27 Ω` + `U2`) |
| `27` / `28` | `GPIO16` / `GPIO17` | `USB_MOUSE_MCU_D+` / `USB_MOUSE_MCU_D-` | Bus **Pico-PIO-USB Host** hacia Mouse (`J2`, pines consecutivos) |
| `20` / `21` | `XIN` / `XOUT` | `XIN` / `XOUT` | Cristal `12 MHz` `ABM8-272-T3` (`R9 = 1 kΩ`, `C1/C2 = 15 pF`) |
| `51..56` | `QSPI_SD3..~SS` | `QSPI_SD0..3`, `QSPI_SCLK`, `QSPI_SS` | Flash externa `W25Q16JVSS` + `SW1 BOOTSEL` (`R11 = 1 kΩ`) |
| `26` | `RUN` | `RUN` | Reset hardware (`R12 = 10 kΩ` pull-up + `SW2 RESET`) |
| `37` | `GPIO25` | `LED_CONN` | Control LED Azul `D2` (`R14 = 1 kΩ`, dispositivo conectado) |
| `19` | `TESTEN` | `GND` | Aterrizado directo al pad térmico central (obligatorio por datasheet) |
| `1,10,22,33,42,49` | `IOVDD` | `+3V3` | Alimentación I/O con banco de desacoplo (`100 nF`) |
| `43,44,48` | `ADC_AVDD`, `VREG_VIN`, `USB_VDD` | `+3V3` | Alimentación analógica, USB y LDO interno (`C5 = 1 µF`) |
| `45` → `23,50` | `VREG_VOUT` → `DVDD` | `+1V1` | Alimentación core `1.1 V` (`C6 = 1 µF`, `C11 = 100 nF`) |
| `57` (EP) | `GND` | `GND` | Pad térmico central con matriz `3 × 3` de vías térmicas a `B.Cu` |

### 5.2 Comparativa de Puertos USB-C (`J1` vs `J2`)

| Señal USB-C | `J1` — Upstream (PC) | `J2` — Downstream (Mouse) |
|---|---|---|
| **Rol** | USB Device (UFP) — **Datos + Energía** | USB Host (PIO-USB) — **Solo Datos** |
| **`VBUS` (`A4/A9/B4/B9`)** | Entrada `5 V` → `F1 (500 mA)` → `U4 (3.3 V)` | **No Conectado (NC)** — Aislado de potencia |
| **`CC1 / CC2` (`A5/B5`)** | `5.1 kΩ` a `GND` (`R1`, `R2`) | **No Conectado (NC)** |
| **`D+ / D-` (`A6/B6`, `A7/B7`)** | `U2 (USBLC6-2SC6)` → `R4/R3 (27 Ω)` → `RP2040 USB` | `U3 (USBLC6-2SC6)` → `R8/R7 (15 kΩ)` + `R6/R5 (27 Ω)` → `GPIO16/17` |
| **`GND / SHIELD`** | Referencia `GND` sólida a plano `B.Cu` | Referencia `GND` sólida a plano `B.Cu` |

---

## 6. Reglas de Manufactura JLCPCB (DRC, ERC y Optimización de Costos)

Configuradas nativamente en [rp2040_smart_mouse_bridge.kicad_pro](file:///Users/francisconava/.gemini/antigravity/scratch/rp2040_smart_mouse_bridge/rp2040_smart_mouse_bridge.kicad_pro) y [rp2040_smart_mouse_bridge.kicad_dru](file:///Users/francisconava/.gemini/antigravity/scratch/rp2040_smart_mouse_bridge/rp2040_smart_mouse_bridge.kicad_dru):

| Regla / Parámetro | Valor Aplicado | Mínimo JLCPCB 2L Gratis | Beneficio Costo / Estética |
|---|---|---|---|
| **Número de Capas** | 2 capas (`F.Cu` + `B.Cu` GND) | 2 capas | Nivel económico base (sin sobrecosto multicapa) |
| **Tamaño de Placa** | `58.0 × 32.0 mm` | `< 100 × 100 mm` | Califica en tarifa prototipo base JLCPCB |
| **Ensamble SMT** | **100 % Cara Superior (`F.Cu`)** | 1 cara | Elimina doble configuración PCBA |
| **Ancho Mín. de Pista** | `0.15 mm` (señal `0.18–0.20 mm`, power `0.35–0.45 mm`) | `0.127 mm` (5 mil) | Margen seguro de rendimiento sin sobrecosto |
| **Clearance Mínimo** | `0.15 mm` | `0.127 mm` (5 mil) | Cero fallos de grabado y soldermask |
| **Vías Estándar** | `Ø 0.60 mm` pad / `Ø 0.30 mm` drill | `0.45 / 0.30 mm` | Evita recargo de microvías (`< 0.30 mm`) |
| **Clearance a Borde** | `0.30 mm` (`0.40 mm` router) | `0.30 mm` | Corte CNC limpio sin exposición de cobre |
| **Pares Diferenciales (`USB_DIFF_90`)** | `0.25 mm` ancho / `0.15 mm` gap (`locked` pre-autoroute) | Estándar | Trazas cortas (`< 16 mm`), 0 vías entre ESD y MCU, sobre plano `B.Cu` continuo |
| **Partes Básicas JLCPCB** | **39 de 41 componentes (95 %)** | — | Solo 2 piezas extendidas (`RP2040` y `ABM8-272-T3`), ahorrando ~\$30–\$40 en tasas de feeders |

---

## 7. Lista de Materiales (BOM) y Datasheets Oficiales Verificados

Archivo listo para subir a JLCPCB SMT: [rp2040_smart_mouse_bridge_bom.csv](file:///Users/francisconava/.gemini/antigravity/scratch/rp2040_smart_mouse_bridge/manufacturing/rp2040_smart_mouse_bridge_bom.csv)

| Ref | Cant. | Valor / MPN | Encapsulado | LCSC # | Clase JLCPCB | Datasheet Oficial |
|---|---:|---|---|---|---|---|
| `U1` | 1 | **RP2040** | QFN-56 (7×7 mm) | `C2040` | Extended | [Raspberry Pi RP2040 PDF](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf) |
| `U2, U3` | 2 | **USBLC6-2SC6** | SOT-23-6 | `C7519` | **Basic** | [STMicro USBLC6-2SC6 PDF](https://www.st.com/resource/en/datasheet/usblc6-2sc6.pdf) |
| `U4` | 1 | **AP2112K-3.3** | SOT-23-5 | `C51118` | **Basic** | [Diodes Inc. AP2112 PDF](https://www.diodes.com/assets/Datasheets/AP2112.pdf) |
| `U5` | 1 | **W25Q16JVSS** | SOIC-8 (208 mil) | `C179173` | **Basic** | [Winbond W25Q16JV PDF](https://www.winbond.com/resource-files/w25q16jv%20revg%2003272018%20plus.pdf) |
| `Y1` | 1 | **ABM8-272-T3** (12 MHz, 10 pF) | SMD 3225 4-Pin | `C2847353` | Extended | [Abracon ABM8 PDF](https://abracon.com/datasheets/ABM8.pdf) |
| `J1, J2` | 2 | **HRO TYPE-C-31-M-12** | USB-C 16P | `C165948` | **Basic** | [HRO TYPE-C-31-M-12 PDF](https://www.lcsc.com/datasheet/lcsc_datasheet_2103041935_HRO-istik-TYPE-C-31-M-12_C2765039.pdf) |
| `F1` | 1 | **PTC 500 mA** | 0805 | `C369159` | **Basic** | [TECHFUSE nSMD050 PDF](https://datasheet.lcsc.com/lcsc/1811151452_TECHFUSE-nSMD050-24V_C369159.pdf) |
| `D1` | 1 | **LED Verde (`PWR`)** | 0603 | `C72043` | **Basic** | [KT-0603G PDF](https://datasheet.lcsc.com/lcsc/2008201031_Hubei-KENTO-Elec-KT-0603G_C72043.pdf) |
| `D2` | 1 | **LED Azul (`CONN`)** | 0603 | `C72041` | **Basic** | [KT-0603B PDF](https://datasheet.lcsc.com/lcsc/2008201031_Hubei-KENTO-Elec-KT-0603B_C72041.pdf) |
| `SW1, SW2` | 2 | **Pulsador SMD** (`BOOT`, `RST`) | TL3342 | `C318884` | **Basic** | [K2-1187SQ PDF](https://datasheet.lcsc.com/lcsc/1811151531_Korean-Hroparts-Elec-K2-1187SQ-C4SW-06_C318884.pdf) |
| `R1, R2` | 2 | `5.1 kΩ` 1% | 0603 | `C23186` | **Basic** | Estándar 0603 (CC1/CC2) |
| `R3..R6` | 4 | `27 Ω` 1% | 0603 | `C22966` | **Basic** | Estándar 0603 (Serie USB) |
| `R7, R8` | 2 | `15 kΩ` 1% | 0603 | `C22809` | **Basic** | Estándar 0603 (Host Pull-Down) |
| `R9, R11, R13, R14` | 4 | `1 kΩ` 1% | 0603 | `C21190` | **Basic** | Estándar 0603 (XOUT / BOOT / LEDs) |
| `R10, R12` | 2 | `10 kΩ` 1% | 0603 | `C25804` | **Basic** | Estándar 0603 (Pull-Up CS / RUN) |
| `C1, C2` | 2 | `15 pF` C0G/NP0 | 0603 | `C1644` | **Basic** | Estándar 0603 (Carga Cristal) |
| `C3, C4` | 2 | `10 µF` 10 V X5R | 0603 | `C19702` | **Basic** | Estándar 0603 (Bulk LDO) |
| `C5, C6` | 2 | `1 µF` 10 V X5R | 0603 | `C15849` | **Basic** | Estándar 0603 (LDO Interno RP2040) |
| `C7..C14` | 8 | `100 nF` 16 V X7R | 0603 | `C14663` | **Basic** | Estándar 0603 (Desacoplo Local) |

---

## 8. Auditoría Real de Verificación (`kicad-cli` 10.0.9)

| Prueba Ejecutada | Resultado | Detalles |
|---|---|---|
| **ERC Esquemático** (`kicad-cli sch erc --severity-all`) | **PASS (0 violaciones)** | 0 errores, 0 advertencias ([erc_report.json](file:///Users/francisconava/.gemini/antigravity/scratch/rp2040_smart_mouse_bridge/erc_report.json)) |
| **DRC PCB + Relleno de Zonas** (`kicad-cli pcb drc --refill-zones --schematic-parity`) | **PASS (0 errores)** | **0 errores**, **0 pistas sin conectar**, **0 discrepancias de paridad** ([drc_report.json](file:///Users/francisconava/.gemini/antigravity/scratch/rp2040_smart_mouse_bridge/drc_report.json)). Solo 5 advertencias informativas menores (4 marcas de borde del conector USB-C al ras de placa + 1 isla diminuta de relleno). |
| **Pre-enrutado Diferencial** | **PASS (76 segmentos bloqueados)** | Ambos pares diferenciales `USB_PC` y `USB_MOUSE` + cristal `XIN/XOUT` enrutados y marcados `(locked yes)` antes del autorouter ([stage3a_diffpairs_prerouted.kicad_pcb](file:///Users/francisconava/.gemini/antigravity/scratch/rp2040_smart_mouse_bridge/stage3a_diffpairs_prerouted.kicad_pcb)). |
| **Paquete de Manufactura JLCPCB** | **EXPORTADO** | Gerbers (`.gtl/.gbl/.gts/.gbs/.gtp/.gbp/.gto/.gbo/.gm1`), Excellon Drill (`.drl`), CPL (`_cpl.csv`), BOM (`_bom.csv`) y modelo 3D `.STEP` (`2.0 MB`). |
