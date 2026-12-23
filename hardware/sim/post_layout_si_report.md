# Post-Layout Signal Integrity (SI) & Full-Wave EM Verification Report — Rev A

**Board:** Wireless Multi-Tool Rev A (`hardware/wireless-multi-tool.kicad_pcb`)  
**Dimensions:** `68.0 × 140.0 mm`, 4-layer rigid PCB (`ENIG-RoHS`)  
**Stackup:** JLCPCB **`JLC04161H-3313`** Controlled-Impedance 4-Layer (`1.6 mm` nominal)  
**Verification Toolchain:**
- **KiCad 9.0.8 CLI DRC (`--schematic-parity --severity-all`)**
- **FieldForge (`0xSufi/fieldforge`)** Shielded Planar Method-of-Moments (`mom`) Full-Wave EM S-Parameter Solver (Touchstone `.s2p` / `.s4p`)
- **Extracted-Geometry `ngspice` (`libngspice.so.0`)** Multi-Branch Distributed Transmission-Line Transient Simulator

> **Toolchain Note on Antmicro `kicad-si-simulation-wrapper`:** Checked upstream repository (`antmicro/kicad-si-simulation-wrapper`); current main branch requires KiCad 10.0.x + Python ≥ 3.13 + Dockerized openEMS. **FieldForge** (`0xSufi/fieldforge`) ran natively on the local KiCad 9 / Python 3.12 environment and delivered full-wave layered-Green's-function planar MoM S-parameters and crosstalk verification directly.

---

## 1. Executive Summary

| Verification Gate | Result | Key Metrics |
|---|---|---|
| **KiCad 9 DRC (`--schematic-parity`)** | **PASS (0 errors)** | `0` DRC errors, `0` unconnected items, `0` schematic parity issues (`3` benign warnings: 2× USB-C edge-overhang silkscreen on `J1`, 1× `U6` library copy notice) |
| **4-Layer Plane Integrity** | **PASS** | `In1.Cu` (`GND`) 100% solid unbroken plane (zero signal cuts); `In2.Cu` clean split `+3V3` / `+3V3_RF` / `VSYS` plane; `U6` RF antenna keepout (`Y = 30.0–37.5 mm`) completely copper-free on all 4 layers |
| **Routing Completion** | **PASS (100%)** | `167` routed nets, `2,450` track segments, `733` vias (including perimeter & island `GND` stitching), `8,228.9 mm` total copper |
| **Single-Ended Impedance (`0.15 mm`)** | **PASS** | `Z0 = 52.3 Ω` (1 oz Cu Hammerstad-Jensen), `61.5 Ω` (zero-thickness MoM sheet), `ε_eff = 3.01–3.09`, `S21 = -0.003 dB @ 50 MHz` (`-0.31 dB @ 2.4 GHz`) |
| **USB-C Full-Speed Diff Pair (`90 Ω`)** | **PASS** | `Zdiff = 91.0 Ω` (1 oz Cu), `Sdd11(90 Ω) = -40.9 dB @ 50 MHz` (`-21.6 dB @ 480 MHz`), `Vmax = 3.43–3.46 V` |
| **40 MHz QSPI / SDIO / SPI2 Transient SI** | **PASS (with FW drive setting)** | **Actionable finding:** Default `GPIO_DRIVE_CAP_2` (`~25 Ω`) causes `3.82–4.18 V` overshoot; configuring ESP32-S3 **`GPIO_DRIVE_CAP_1` (`~45 Ω`)** critically damps every bus to **`≤ 3.39 V` (`≤ +90 mV`)** across all endpoints |
| **Worst-Case Parallel Crosstalk (Full-Wave MoM)** | **PASS** | Tightest routed couple (`I2S_DOUT / LCD_CS`, `0.129 mm` gap, `26.7 mm` run): **NEXT = `-48.3 dB`**, **FEXT = `-53.3 dB`** at `40 MHz` (`-34.4 / -39.4 dB` at `200 MHz`) |
| **I²C 400 kHz Fast-Mode Bus** | **PASS** | `C_total = 72.8 / 73.6 pF` (`< 400 pF` spec), `t_r (30–70%) = 136 / 138 ns` (`< 300 ns` spec), `V_OL = 26.8 mV` |
| **BNO085 32.768 kHz Crystal Budget** | **PASS** | `XIN32` `3.61 pF` / `XOUT32` `4.71 pF` stray → effective `C_L = 13.07 pF` (target `12.5 pF ± 1.5 pF`) |

---

## 2. Embedded 4-Layer Controlled-Impedance Stackup (`JLC04161H-3313`)

Embedded directly in `hardware/wireless-multi-tool.kicad_pcb` (`(setup (stackup ...))`):

| Layer | Type | Thickness | Material / Properties | Function |
|---|---|---|---|---|
| `F.Mask` | Solder Mask | `0.010 mm` | Green / Matte Black | Top solder mask |
| **`F.Cu`** | Copper (1 oz) | **`0.035 mm`** | Electrodeposited Cu | Signal (vertical Manhattan + UI/LEDs) |
| `dielectric 1` | Prepreg (`3313`) | **`0.0994 mm`** | `FR4-3313`, `ε_r = 4.05`, `tanδ = 0.020` | Controlled-impedance microstrip dielectric |
| **`In1.Cu`** | Copper (0.5 oz) | **`0.0152 mm`** | Electrodeposited Cu | **Solid unbroken `GND` reference plane** |
| `dielectric 2` | Core | `1.265 mm` | `FR4`, `ε_r = 4.60`, `tanδ = 0.020` | Structural core |
| **`In2.Cu`** | Copper (0.5 oz) | **`0.0152 mm`** | Electrodeposited Cu | **Split power plane (`+3V3`, `+3V3_RF`, `VSYS`)** |
| `dielectric 3` | Prepreg (`3313`) | **`0.0994 mm`** | `FR4-3313`, `ε_r = 4.05`, `tanδ = 0.020` | Controlled-impedance microstrip dielectric |
| **`B.Cu`** | Copper (1 oz) | **`0.035 mm`** | Electrodeposited Cu | Signal (horizontal Manhattan + MCUs/Power/RF) |
| `B.Mask` | Solder Mask | `0.010 mm` | Green / Matte Black | Bottom solder mask |

- **JLCPCB Fab Order Notes:** Specify **`JLC04161H-3313`** 4-layer stackup, `1.6 mm` finished thickness, `ENIG-RoHS` finish (recommended for `U1` `0.40 mm` X2QFN-12, `U12` BNO085 LGA-28, and `J4` `0.50 mm` EYESPI ZIF). Minimum routed trace/space = `0.13 mm / 0.127 mm` (`5.1 / 5.0 mil`); minimum via = `0.45 mm` pad / `0.25 mm` drill (`0.50 / 0.30 mm` for >95% of vias); minimum hole-to-copper clearance = `0.20 mm`.

---

## 3. Extracted Routed Net Lengths & Skew Audit

Measured directly from the final routed copper geometry in `hardware/wireless-multi-tool.kicad_pcb`:

| Bus / Group | Net | Total Copper (mm) | Source → Primary Target (mm) | Vias | Skew / Budget Assessment |
|---|---|---:|---:|---:|---|
| **40 MHz QSPI** | `QSPI_SCK` | `206.81` | `U6.32 → U8.8`: `74.59` (`TP24`: `176.5`) | 10 | Multi-drop bus (`U8`, `J8`, `J9`, `J10`, `TP24`); use `GPIO_DRIVE_CAP_1` |
| **40 MHz QSPI** | `QSPI_D0` | `216.37` | `U6.33 → U8.9`: `104.53` (`TP25`: `150.2`) | 10 | Max `U6→U8` skew vs `SCK`: `29.9 mm` (`~180 ps`, `<0.8%` of `25 ns` period) |
| **40 MHz QSPI** | `QSPI_D1` | `236.11` | `U6.34 → U8.4`: `66.12` (`TP26`: `198.7`) | 11 | Rerouted cleanly below `U6` antenna keepout (`Y ≥ 38.58 mm`) |
| **40 MHz QSPI** | `QSPI_D2` | `31.19` | `U6.8 → U8.16`: `31.16` | 2 | Short direct `U6↔U8` link (`Δ = 1.14 mm` vs `D3`) |
| **40 MHz QSPI** | `QSPI_D3` | `32.31` | `U6.9 → U8.17`: `32.30` | 2 | Short direct `U6↔U8` link |
| **40 MHz SDIO** | `SD_CLK` | `92.16` | `U6.4 → J5.5`: `92.17` | 4 | Skew across `CLK/CMD/D0` = **`3.85 mm` (`~23 ps`)** — excellent |
| **40 MHz SDIO** | `SD_CMD` | `106.71` | `U6.5 → J5.3`: `93.35` (`R16`: `+11.3`) | 5 | Pull-up `R16` sits immediately past `J5` |
| **40 MHz SDIO** | `SD_D0` | `106.66` | `U6.6 → J5.7`: `89.50` (`R17`: `+13.6`) | 6 | Pull-up `R17` sits immediately past `J5` |
| **40 MHz SPI2 (LCD)** | `LCD_SCK` | `56.83` | `U6.20 → J4.15`: `56.83` | 3 | **`0.21 mm` (`1.3 ps`)** skew vs `LCD_MOSI` — matched |
| **40 MHz SPI2 (LCD)** | `LCD_MOSI` | `56.62` | `U6.19 → J4.14`: `56.62` | 3 | Matched to `LCD_SCK` |
| **40 MHz SPI2 (LCD)** | `LCD_CS` | `56.90` | `U6.18 → J4.10`: `56.90` | 3 | Matched to `LCD_SCK` |
| **USB-C Full-Speed** | `USB_D+` (full path) | `121.86` | `J1 → D1 → R14 → U6`: `9.0 + 90.9 + 21.9` | 8 | Total pair delta `ΔL = 22.1 mm` (`~135 ps` vs `±1,000 ps` USB FS spec) |
| **USB-C Full-Speed** | `USB_D-` (full path) | `143.93` | `J1 → D1 → R13 → U6`: `7.2 + 109.3 + 27.4` | 12 | Well inside 12 Mbps Full-Speed skew & eye budget |
| **C5 USB Debug** | `C5_USB_DP / DM` | `27.74 / 31.05` | `U8 → J7` | 0 / 0 | Direct single-layer route, `ΔL = 3.31 mm`, `0` vias |
| **I²C Shared Bus** | `I2C_SCL / SDA` | `221.59 / 232.47` | 10-node bus (`2.2 kΩ` pull-ups) | 14 / 13 | `72.8 / 73.6 pF` total bus load (`< 400 pF` spec) |
| **32.768 kHz XTAL** | `XIN32 / XOUT32` | `18.80 / 22.39` | `U12 ↔ Y1`: `7.27 / 7.20 mm` | 0 / 2 | Effective `C_L = 13.07 pF` with `22 pF` load caps |

---

## 4. FieldForge Full-Wave Planar MoM EM Verification

All EM simulations were executed using **FieldForge (`mom.rooftop.RooftopZ` + `mom.shielded.Stack`)** with exact `JLC04161H-3313` lossy dielectric (`h = 0.0994 mm`, `ε_r = 4.05(1 - j0.020)`). Generated Touchstone files are archived alongside this report in `hardware/sim/`.

### 4.1 Single-Ended `0.15 mm` Microstrip ([wmt_microstrip_015mm.s2p](wmt_microstrip_015mm.s2p), `L = 24 mm`)

| Freq (MHz) | MoM `Z0` (0-thick, Ω) | 1 oz Cu `Z0` (Ω) | `ε_eff` | Loss `α` (dB/cm) | `S11` (dB, 50 Ω) | `S21` (dB, 24 mm) |
|---:|---:|---:|---:|---:|---:|---:|
| 50 | 61.47 | 52.3 | 3.011 | 0.0014 | -40.82 | -0.003 |
| 100 | 61.47 | 52.3 | 3.011 | 0.0028 | -34.81 | -0.007 |
| 200 | 61.47 | 52.3 | 3.011 | 0.0056 | -28.83 | -0.017 |
| 400 | 61.47 | 52.3 | 3.011 | 0.0111 | -22.97 | -0.044 |
| 800 | 61.49 | 52.3 | 3.011 | 0.0222 | -17.56 | -0.123 |
| 1200 | 61.53 | 52.3 | 3.011 | 0.0333 | -15.04 | -0.213 |
| 2400 | 61.82 | 52.3 | 3.011 | 0.0666 | -14.98 | -0.310 |

> *Note:* FieldForge's planar rooftop MoM solves a zero-thickness copper sheet (`t = 0`, air above), yielding `Z0 = 61.5 Ω`. Including `1 oz` (`35 µm`, `t/h = 0.35`) copper sidewall capacitance and `10 µm` solder mask reduces `Z0` by `~9 Ω` to **`52.3 Ω`** (Hammerstad-Jensen), matching the `50 Ω` target within `+4.6%`.

### 4.2 Coupled `USB_D+ / USB_D-` Differential Pair ([wmt_usb_diffpair.s4p](wmt_usb_diffpair.s4p), `w = 0.16 mm`, `gap = 0.20 mm`, `L = 24 mm`)

| Freq (MHz) | MoM `Zdiff` (0-thick, Ω) | 1 oz Cu `Zdiff` (Ω) | `Sdd11` (90 Ω, dB) | `Sdd21` (90 Ω, dB) | `Scd21` (dB) |
|---:|---:|---:|---:|---:|---:|
| 50 | 110.92 | 91.0 | -40.93 | -0.003 | < -240 |
| 100 | 110.92 | 91.0 | -34.92 | -0.007 | < -240 |
| 240 | 110.93 | 91.0 | -27.38 | -0.020 | < -240 |
| 480 | 110.94 | 91.0 | -21.57 | -0.056 | < -240 |
| 1000 | 110.99 | 91.0 | -16.13 | -0.164 | < -240 |

### 4.3 Worst-Case Routed Parallel Crosstalk Couples (4-Port Full-Wave MoM)

Extracted by scanning every parallel same-layer track pair across `F.Cu` and `B.Cu` on the routed board and solving the worst offenders in FieldForge:

| Routed Pair | Overlap (mm) | Min Edge Gap (`Gap/H`) | Touchstone File | 40 MHz NEXT / FEXT | 120 MHz NEXT / FEXT | 200 MHz (5th Harm.) NEXT / FEXT | Verdict |
|---|---:|---:|---|---:|---:|---:|---|
| **`I2S_DOUT` ↔ `LCD_CS`** *(worst case)* | 26.7 | `0.129 mm` (`1.30×H`) | [wmt_xtalk_gap013mm.s4p](wmt_xtalk_gap013mm.s4p) | `-48.29 / -53.26 dB` | `-38.78 / -43.74 dB` | **`-34.40 / -39.36 dB`** (`<1.9%`) | **PASS** |
| **`I2S_BCLK` ↔ `QSPI_D0`** | 23.9 | `0.181 mm` (`1.82×H`) | [wmt_xtalk_gap018mm.s4p](wmt_xtalk_gap018mm.s4p) | `-51.91 / -56.08 dB` | `-42.39 / -46.56 dB` | **`-38.01 / -42.17 dB`** (`<1.3%`) | **PASS** |
| **`QSPI_SCK` ↔ `SD_CLK`** | 19.3 | `0.419 mm` (`4.21×H`) | [wmt_xtalk_gap042mm.s4p](wmt_xtalk_gap042mm.s4p) | `-64.03 / -66.47 dB` | `-54.51 / -56.94 dB` | **`-50.10 / -52.53 dB`** (`<0.3%`) | **PASS** |

Because `In1.Cu` is an unbroken `GND` plane only `0.0994 mm` (`3.9 mil`) below `F.Cu`, field confinement is tight and even the closest parallel run on the entire PCB exhibits `< 2%` crosstalk at the 5th harmonic of `40 MHz`.

---

## 5. Extracted-Tree `ngspice` Transient SI & Firmware Drive-Strength Audit

Every branch, junction, stub (including test points `TP24–TP26`), and via parasitic (`0.5 nH` / `0.35 pF` per via) was extracted directly from `hardware/wireless-multi-tool.kicad_pcb` and simulated in `ngspice` (`52.3 Ω` distributed T-lines + AC skin resistance + `5 pF` IC / `4 pF` connector / `1.5 pF` TP loads).

### 5.1 ESP32-S3 Drive-Strength Sweep (`40 MHz` High-Speed Buses)

| Net (Driver → Target) | `GPIO_DRIVE_CAP_2` (`25 Ω`, `t_r=1.5 ns`)<br>Target `Vmax` (Board Worst) / `Vhi_min` | **`GPIO_DRIVE_CAP_1` (`45 Ω`, `t_r=2.2 ns`)**<br>Target `Vmax` (Board Worst) / `Vhi_min` | `GPIO_DRIVE_CAP_0` (`60 Ω`, `t_r=2.8 ns`)<br>Target `Vmax` (Board Worst) / `Vhi_min` | Recommended Setting |
|---|---|---|---|---|
| **`QSPI_SCK`** (`U6.32 → U8.8`) | `4.00 V` (`4.01 V`) / `2.50 V` *(overshoot)* | **`3.33 V` (`3.33 V`) / `2.51 V`** | `3.27 V` (`3.29 V`) / `2.50 V` | **`GPIO_DRIVE_CAP_1`** |
| **`QSPI_D0`** (`U6.33 → U8.9`) | `3.85 V` (`3.85 V`) / `2.50 V` *(overshoot)* | **`3.35 V` (`3.39 V`) / `2.50 V`** | `2.95 V` (`3.02 V`) / `2.50 V` | **`GPIO_DRIVE_CAP_1`** |
| **`QSPI_D1`** (`U6.34 → U8.4`) | `3.75 V` (`4.08 V`) / `2.53 V` *(overshoot)* | **`3.31 V` (`3.34 V`) / `2.51 V`** | `3.28 V` (`3.32 V`) / `2.50 V` | **`GPIO_DRIVE_CAP_1`** |
| **`QSPI_D2`** (`U6.8 → U8.16`) | `3.54 V` (`3.54 V`) / `2.56 V` | **`3.30 V` (`3.30 V`) / `2.54 V`** | `3.30 V` (`3.30 V`) / `2.54 V` | **`GPIO_DRIVE_CAP_1`** |
| **`QSPI_D3`** (`U6.9 → U8.17`) | `3.55 V` (`3.55 V`) / `2.57 V` | **`3.30 V` (`3.30 V`) / `2.54 V`** | `3.30 V` (`3.30 V`) / `2.54 V` | **`GPIO_DRIVE_CAP_1`** |
| **`SD_CLK`** (`U6.4 → J5.5`) | `4.18 V` (`4.18 V`) / `2.60 V` *(overshoot)* | **`3.38 V` (`3.38 V`) / `2.57 V`** | `3.30 V` (`3.30 V`) / `2.52 V` | **`GPIO_DRIVE_CAP_1`** |
| **`LCD_SCK`** (`U6.20 → J4.15`) | `3.82 V` (`3.82 V`) / `2.56 V` *(overshoot)* | **`3.34 V` (`3.34 V`) / `2.53 V`** | `3.30 V` (`3.30 V`) / `2.51 V` | **`GPIO_DRIVE_CAP_1`** |

> **Firmware Bring-Up Requirement:** In ESP-IDF board init on `ESP32-S3` (`U6`) and `ESP32-C5` (`U8`), configure `gpio_set_drive_capability(pin, GPIO_DRIVE_CAP_1)` on `QSPI_SCK`, `QSPI_D0–D3`, `SD_CLK`, `SD_CMD`, `SD_D0`, `LCD_SCK`, and `LCD_MOSI`. Matching the driver's `~45 Ω` output impedance to the `52.3 Ω` PCB trace eliminates reflections from both the multi-drop `J8/J9/J10` branches and the bottom-edge `TP24–TP26` test-point stubs (`Vmax ≤ 3.39 V` everywhere, well below the `3.6 V` absolute maximum GPIO rating).

### 5.2 USB-C Full-Speed (`12 Mbps`), I²C (`400 kHz`), and `32.768 kHz` XTAL

- **`USB_D+` / `USB_D-`:** `Vmax = 3.43 V / 3.46 V` (`+132 / +158 mV`), `t_r = 3.05 / 2.98 ns`, zero threshold dips or ringback. `R13 = R14 = 22 Ω` series termination resistors provide built-in source damping.
- **`I2C_SCL` (`221.6 mm`, `14 vias`):** `C_trace = 29.8 pF` + `C_pins = 43.0 pF` = **`72.8 pF`** (I²C Fast-Mode max `400 pF`); `2.2 kΩ` pull-up gives `t_r (30–70%) = 136.0 ns` (max `300 ns`), `V_OL = 26.8 mV`. **PASS.**
- **`I2C_SDA` (`232.5 mm`, `13 vias`):** `C_trace = 30.6 pF` + `C_pins = 43.0 pF` = **`73.6 pF`**; `t_r (30–70%) = 138.0 ns` (max `300 ns`), `V_OL = 26.8 mV`. **PASS.**
- **`BNO085 32.768 kHz XTAL` (`Y1`, `C45 = C46 = 22 pF`):** `XIN32` `C_stray = 3.61 pF`, `XOUT32` `C_stray = 4.71 pF` → `C_L,eff = (25.61 × 26.71) / (25.61 + 26.71) = 13.07 pF` (within `±0.6 pF` of `12.5 pF` nominal crystal load capacitance). **PASS.**

---

## 6. Readiness for Fabrication

The Wireless Multi-Tool Rev A PCB passes **all** electrical (ERC), physical (DRC), schematic-to-PCB parity, 4-layer plane integrity, full-wave FieldForge EM S-parameter/crosstalk, and extracted-tree `ngspice` transient SI gates and is ready for Gerber / drill / BOM / CPL export to JLCPCB (`JLC04161H-3313` 4-layer ENIG).
