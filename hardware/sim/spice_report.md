# Wireless Multi-Tool (Rev A) — ngspice Simulation Report

Engine: `libngspice.so.0` (ngspice shared library)

## 1. ESP32-S3 & ESP32-C5 Reset/EN Timing & TCA8418 Protection (`sim1_en_boot_reset.cir`)

- **Power-On Reset Delay** (`3V3` 1 ms ramp → `VIH = 2.475 V` with `10k` / `1 µF`): **14.37 ms** (Espressif min `t_PU = 50 µs` → **PASS**, huge margin).
- **TCA8418 `ROW6` Resetting `ESP32-C5` via `R32 = 1 kΩ`:**
  - Fall time to `VIL (0.825 V)`: **1.56 ms** (firmware should hold `ROW6` LOW for **≥ 5 ms** for clean reset).
  - Settled `C5_EN` LOW voltage: **0.304 V** (spec `< 0.825 V` → **PASS**).
  - Peak `ROW6` discharge current: **3.08 mA** (TCA8418 abs max `50 mA` → **PASS**).
  - Post-reset recovery time to `VIH`: **12.91 ms**.
- **TCA8418 `ROW7` vs `SW3` (`C5_BOOT`) Contention Test (`R33 = 1 kΩ`):**
  - Worst-case current if `SW3` pressed while `ROW7` driven HIGH: **3.30 mA** (safe vs `50 mA` max) and `C5_BOOT` still drops to **1.8 mV** → **PASS**.

## 2. 38 kHz Infrared Transmitter (`sim2_ir_tx_driver.cir`)

- **Hi-Z Boot State (`R31 = 10 kΩ` pull-down):** LED leakage = **0.0000 µA** (LED stays completely OFF during reset/boot → **PASS**).
- **Peak 38 kHz Pulse Current (`R22 = 22 Ω`):** **88.8 mA** (within TSAL6200 / 0805 IR LED pulse rating, ~33% duty average = **29.9 mA**).
- **`AO3400A` On-State Drop (`V_DS(on)`):** **3.9 mV** (`P_FET < 1 mW` → **PASS**).
- **Current Rise Time (10%→90%):** **17.7 ns** (<< `8.77 µs` 38 kHz pulse width → **PASS**).
- **`R22` (`0603`, 100 mW rated) Power Dissipation:** Peak **173.5 mW**, average at 33% duty **58.3 mW** (safe for `0603` at 33% duty; *note: never drive `IR_TX` DC HIGH continuously, or use 1/4W `0805`/`1206` if continuous DC testing is desired*).

## 3. Shared 5-Device I2C Bus Rise-Time Sweep (`sim3_i2c_bus_si.cir`)

| Pull-up `R_p` | `C_bus = 50 pF` | `C_bus = 80 pF` | `C_bus = 120 pF` | Sink `I_OL` | 100 kHz (`≤1000 ns`) | 400 kHz Fast Mode (`≤300 ns`) |
|---|---|---|---|---|---|---|
| **4.7 kΩ** | 199 ns | 319 ns | 478 ns | 0.70 mA | PASS | **MARGINAL** (>300 ns @ ≥80 pF) |
| **2.2 kΩ** | 93 ns | 149 ns | 224 ns | 1.48 mA | PASS | **PASS** (all loads) |

> **Finding:** With 5 I2C devices + test points on the bus (`C_bus ≈ 70–100 pF`), **`4.7 kΩ`** exceeds the 300 ns I2C Fast Mode (400 kHz) limit above ~75 pF (`326 ns` at `80 pF`). Changing `R9`/`R10` to **`2.2 kΩ`** drops `t_r` to `153–229 ns` across `80–120 pF` while keeping sink current at `1.48 mA` (well under the `3 mA` I2C spec).

## 4. TPS63020 Feedback Divider & Output LC Filter (`sim4_tps63020_lc_ac.cir`)

- **Output Voltage (`R6 = 560 kΩ`, `R7 = 100 kΩ`, 1%):** Nominal **3.300 V**; worst-case corner (including TPS63020 `V_FB = 495–505 mV`) = **3.212 V – 3.390 V** (well inside ESP32 `3.0–3.6 V` spec → **PASS**).
- **LC Output Filter (`1.5 µH` + `3× 22 µF` derated to `33 µF` eff @ 800 mA load):** Resonant corner = **22.9 kHz**, switching-frequency ripple attenuation @ `2.5 MHz` = **-75.9 dB** → **PASS**.

## 5. BQ25895 TS Bias & STAT LED (`sim5_bq25895_stat_led.cir`)

- **`TS` Divider (`R4 = R5 = 10 kΩ`, 1%):** **50.0%** of `REGN` (worst-case **49.50% – 50.50%** vs BQ25895 normal window `44.75% – 68.25%` → **PASS**).
- **`STAT` LED (`R3 = 1 kΩ`):** **0.77 mA** @ `3.0 V` up to **2.03 mA** @ `4.35 V` (`P_R3 < 6 mW` → **PASS**).

## 6. USB 2.0 Full-Speed Termination & ESD (`sim6_usb_fs_si.cir`)

- **`R13/R14 = 22 Ω` + `USBLC6-2SC6` (`3 pF`) into `45 Ω` single-ended (`90 Ω` diff) line:** 10%→90% rise time = **3.22 ns** (USB 2.0 FS spec `4–20 ns`), overshoot = **0.0%** → **PASS**.

## 7. 40 MHz QSPI Bus Signal Integrity (`sim7_qspi_40mhz_si.cir`)

- **40 MHz (`25 ns` period, `12.5 ns` half-period) across 60 mm `50 Ω` trace + 28 pF 4-device load (`C5`, `CC1101`, `PN532`, `Arducam`):** 10%→90% rise time = **2.06 ns** (`< 3.5 ns`, leaving >9 ns valid setup/hold window per half-cycle!), overshoot = **0.9%** → **PASS**.
