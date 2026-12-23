# Wireless Multi-Tool — Design Spec (Rev A v2)

Source: `Wireless Multi-Tool Design.pdf` (Gemini architecture + BOM), upgraded with a
**40 MHz 4-bit QSPI** inter-chip link, full-duplex **I2S speaker + microphone**, **SPI camera**,
**9-axis sensor-fusion IMU (`BNO085`)**, and full bring-up reworkability (`0603` passives, power switch, isolation jumpers,
and 29 test points).

## 0. Build strategy

| Phase | Board | Contents |
|---|---|---|
| **Rev A — carrier** | 4-layer, JLC PCBA for fine-pitch parts, hand-solder headers/modules | On-board: power (USB-C, USBLC6-2SC6, TUSB320LAI, BQ25895, TPS63020, MAX17048, AP2112K-3.3, `SW5` power switch, `JP1–JP3` jumpers), `ESP32-S3-WROOM-1-N16R8`, `ESP32-C5-WROOM-1U-N8R8`, `TCA8418` + 5×4 keypad (with `S1–S4` display soft keys), **2× 8-LED addressable RGB bars (`16× WS2812B-2020`, power-gated via `AO3401A`)**, **Qwiic / STEMMA QT I²C expansion (`J12`)**, Hirose DM3AT microSD, IR transceiver (`TSOP38238` + `AO3400A`/940 nm LED), `MAX98357A` I2S 3W speaker amp, `ICS-43434` I2S MEMS mic, `BNO085` 9-axis sensor-fusion IMU (+ 32.768 kHz crystal). **Socketed 0.1" breakouts**: 2.0" ST7789 SPI display, CC1101 module (SMA), PN532 module (SPI), LF RFID 125 kHz breakout, Arducam Mega 3MP/5MP SPI camera, 4 Ω JST-PH speaker |
| **Rev B — integrated** | 4-layer, impedance-controlled, full PCBA | Same netlist/firmware, radios chip-down: CC1101 + balun + SMA, ST25R3916 + tuned PCB coil, EM4095 + 125 kHz coil, bare FPC ST7789 display |

## 1. Block diagram

```mermaid
flowchart LR
  USB["USB-C 16P + USBLC6-2SC6 ESD"] --> CCIC["TUSB320LAI CC controller (I2C 0x47)"]
  USB --> CHG["BQ25895 charger / power-path (I2C 0x6A)"]
  BAT["1S LiPo 3000 mAh"] <--> CHG
  CHG -- VSYS --> BB["SW5 + TPS63020 buck-boost +3V3"]
  CHG -- VSYS --> LDO["AP2112K-3.3 clean RF LDO (+3V3_RF)"]
  CHG -- VSYS --> SPK["MAX98357A I2S 3W Amp + Speaker"]
  BAT --> FG["MAX17048 fuel gauge (I2C 0x36)"]

  USB -- "D+/D-" --> S3["ESP32-S3-WROOM-1-N16R8 (Brain, UI, Wi-Fi #1, BLE)"]
  S3 -- "SPI2 (dedicated)" --> LCD["2.0in ST7789 240x320"]
  S3 -- "SDMMC 1-bit 40MHz" --> SD["microSD (Hirose DM3AT)"]
  S3 -- "I2C (2.2k pull-ups)" --> KP["TCA8418 keypad + IRQ aggregator (0x34)"]
  S3 -- "I2C" --> IMU["BNO085 9-Axis Fusion IMU (0x4A)"]
  S3 -- "I2C" --> CHG
  S3 -- "I2C" --> FG
  S3 -- "I2C" --> CCIC
  S3 -- "I2S Full-Duplex" --> SPK
  S3 -- "I2S Full-Duplex" --> MIC["ICS-43434 MEMS Mic"]
  S3 -- "40MHz 4-bit QSPI3 (160Mbps) + UART0 flash" --> C5["ESP32-C5-WROOM-1U-N8R8 (Wi-Fi #2 2.4/5GHz, 802.15.4, BLE) U.FL"]
  S3 -- "QSPI3 (1-bit SPI)" --> CC["CC1101 sub-GHz + SMA"]
  S3 -- "QSPI3 (1-bit SPI)" --> NFC["PN532 (Rev A) / ST25R3916 (Rev B) NFC"]
  S3 -- "QSPI3 (1-bit SPI)" --> CAM["Arducam Mega 3MP/5MP SPI Camera"]
  KP -- "C5_EN/BOOT (1k), RF_PWR_EN, AMP_SD, LCD_RST" --> C5
  C5 -- "RMT" --> IR["TSOP38238 + AO3400A / 940nm LED"]
  C5 -- "GPIO/RMT/UART" --> LF["125 kHz LF RFID (EM4095 / RDM6300)"]
```

## 2. ESP32-S3-WROOM-1-**N16R8** pin map (31 / 31 usable GPIOs allocated)

N16R8 uses Octal PSRAM → GPIO 26–37 unavailable. Straps: 0, 3, 45, 46 (45/46 left NC).

| GPIO | Module Pin | Net | Subsystem / Notes |
|---|---|---|---|
| 0 | 27 | `BOOT` (`SW2`) | Strap, external 10k pull-up + tactile button to GND |
| 1 | 39 | `CC_GDO0` | CC1101 raw OOK capture/TX via RMT |
| 2 | 38 | `CAM_CS` | Arducam Mega SPI Camera CS (`10k` pull-up to `+3V3`) |
| 3 | 15 | `C5_IRQ` | ESP32-C5 QSPI data-ready handshake (`EFUSE_STRAP_JTAG_SEL=0` default) |
| 4 / 5 / 6 | 4 / 5 / 6 | `SD_CLK`, `SD_CMD`, `SD_D0` | MicroSD 1-bit SDIO (40 MHz ≈ 5 MB/s; `DAT1/2/3` pulled high via 10k) |
| 7 | 7 | `C5_CS` | ESP32-C5 40 MHz QSPI Slave CS (`10k` pull-up to `+3V3`) |
| 8 / 9 | 12 / 17 | `I2C_SDA`, `I2C_SCL` | Shared 5-slave I2C bus (`2.2k` pull-ups, ngspice-verified for 400 kHz) |
| 10 / 11 / 12 / 13 | 18 / 19 / 20 / 21 | `LCD_CS`, `LCD_MOSI`, `LCD_SCK`, `LCD_DC` | Dedicated `SPI2` display bus (`ST7789`, up to 80 MHz DMA) |
| 14 | 22 | `I2S_BCLK` | Shared I2S Bit Clock (Speaker `MAX98357A` + Mic `ICS-43434`) |
| 15 / 16 | 8 / 9 | `QSPI_D2`, `QSPI_D3` | 4-bit `QSPI3` upper data lines (WP / HD to ESP32-C5) |
| 17 / 18 | 10 / 11 | `S3_TX_C5_RX`, `C5_TX_S3_RX` | UART1 ↔ C5 UART0 (in-circuit C5 flashing & bootloader) |
| 19 / 20 | 13 / 14 | `USB_D-`, `USB_D+` | Native USB-C (CDC serial console, JTAG, flashing; 22 Ω series + ESD) |
| 21 | 23 | `LCD_BL` | Backlight PWM (`10k` pull-down keeps off at reset) |
| 38 | 31 | `KEY_INT` | `TCA8418 ~INT` (aggregates Keypad + `PWR_INT` + `NFC_IRQ` + `IMU_INT` + `CC_GDO2`) |
| 39 / 40 / 41 | 32 / 33 / 34 | `QSPI_SCK`, `QSPI_D0`, `QSPI_D1` | Shared 40 MHz `QSPI3` bus (`C5` 4-bit QSPI; `CC1101`, `PN532`, `Arducam` 1-bit SPI) |
| 42 | 35 | `CC_CS` | CC1101 CS (`10k` pull-up to `+3V3_RF` — no ESD back-powering!) |
| 43 | 37 | `I2S_DOUT` | Speaker I2S data (`MAX98357A` hard-muted at boot via `AMP_SD` `100k` pull-down) |
| 44 | 36 | `I2S_DIN` | MEMS Mic I2S data (`ICS-43434`, `100k` pull-down `R36`) |
| 45 / 46 | 26 / 16 | `NC` | Unused straps left at internal defaults |
| 47 | 24 | `NFC_CS` | PN532 / ST25R3916 CS (`10k` pull-up to `+3V3_RF`) |
| 48 | 25 | `I2S_LRCLK` | Shared I2S Word Select / LRCLK (Speaker + Mic) |

## 3. I2C bus (5 slave devices, zero collisions) & TCA8418 allocation

| Device | Ref | 7-bit Address | Notes |
|---|---|---|---|
| TCA8418RTWR | `U7` | `0x34` | Fixed; keypad scanner + system GPIO + interrupt aggregator (`KEY_INT`) |
| MAX17048G+T10 | `U3` | `0x36` | Fixed; `~ALRT` → `PWR_INT` |
| TUSB320LAI | `U1` | `0x47` | `ADDR = GND`; `PORT = GND` (UFP w/ dead-battery Rd); `~INT` → `PWR_INT` |
| **BNO085** | `U12` | **`0x4A`** | `SA0=GND` (`0x4A`), `PS0=PS1=GND` (I2C), `~H_CSN` pulled HIGH, `100 nF` `CAP`, `32.768 kHz` XTAL + `22 pF` caps; `~H_INTN` → `IMU_INT` |
| BQ25895RTW | `U2` | `0x6A` | Fixed; `~INT` → `PWR_INT` |

### TCA8418 pins (18 / 18 pins utilized cleanly)

- **Keypad 5×4 = 20 keys (`ROW0..4`, `COL0..3`):** Row 0 contextual soft keys (`S1–S4`) directly beneath the 2.0" display + `LT, UP, DN, RT` + `0–9`, `*`, `#`
- **Outputs (5 pins):**
  - `ROW5` → `LCD_RST` (`10k` pull-up)
  - `ROW6` → `1 kΩ` (`R32`) → `C5_EN` (`10k` pull-up + `1 µF` RC delay)
  - `ROW7` → `1 kΩ` (`R33`) → `C5_BOOT` (`10k` pull-up + `SW3` recovery button)
  - `COL4` → `RF_PWR_EN` (`100k` pull-down, enables `AP2112K-3.3`)
  - `COL5` → `AMP_SD` (`100k` pull-down, keeps `MAX98357A` muted at boot; HIGH = mono `(L+R)/2` active!)
- **Aggregated Interrupt Inputs (4 pins — hardware interrupt-on-change raises `KEY_INT`):**
  - `COL6` ← `PWR_INT` (`TUSB320` + `BQ25895` + `MAX17048`, `10k` pull-up)
  - `COL7` ← `NFC_IRQ` (`PN532` / `ST25R3916`)
  - `COL8` ← `IMU_INT` (`BNO085 ~H_INTN` sensor-fusion / tap / wake interrupt)
  - `COL9` ← `CC_GDO2` (`CC1101` secondary status)

## 4. ESP32-C5-WROOM-1U-N8R8 pin map (Native 40 MHz IOMUX QSPI Slave)

| GPIO | Module Pin | Net | Function |
|---|---|---|---|
| EN | 3 | `C5_EN` | Enable ← TCA8418 `ROW6` via `1k` (`10k` pull-up + `1 µF` RC delay) |
| 6 | 8 | `QSPI_SCK` | Native `FSPICLK` (40 MHz QSPI Slave!) |
| 10 | 12 | `C5_CS` | Native `FSPICS0` |
| 7 | 9 | `QSPI_D0` | Native `FSPID` (MOSI / D0) |
| 2 | 4 | `QSPI_D1` | Native `FSPIQ` (MISO / D1) |
| 5 | 16 | `QSPI_D2` | Native `FSPIWP` (D2) |
| 4 | 17 | `QSPI_D3` | Native `FSPIHD` (D3) |
| 24 | 23 | `C5_IRQ` | Data-ready handshake → S3 `GPIO3` (strap-free) |
| 11 / 12 | 25 / 24 | `C5_TX_S3_RX` / `S3_TX_C5_RX` | UART0 ↔ S3 UART1 (in-circuit bootloader flashing) |
| 28 | 15 | `C5_BOOT` | Download boot ← TCA8418 `ROW7` via `1k` + `SW3` button + `10k` pull-up |
| 0 | 6 | `IR_RX` | `TSOP38238` 38 kHz IR receiver (strap-free, `10k` pull-up) |
| 1 | 7 | `IR_TX` | `100 Ω` gate + `10k` pull-down → `AO3400A` N-FET → 940 nm IR LED (`22 Ω` `0805` 1/4W) |
| 8 / 9 / 23 / 25 | 10 / 11 / 21 / 26 | `LF_SHD`, `LF_MOD`, `LF_DEMOD`, `LF_CLK` | 125 kHz LF RFID header `J6` |
| 13 / 14 | 13 / 14 | `C5_USB_DM`, `C5_USB_DP` | Recovery USB Serial/JTAG header `J7` |
| 3 | 5 | `LED_PWR_N` | Active-LOW gate to `AO3401A` (`Q2`) P-FET powering `+3V3_LED` (`0 µA` sleep!) |
| 26 | 27 | `LED_DATA` | Hardware RMT 1-wire data (`330 Ω` `R44`) → 2× 8-LED `WS2812B-2020` RGB bars (`D4–D19`) |

## 4b. Rev A breakout & expansion connectors (All SMD — Zero Front Through-Holes!)

- **Display (`J4`, 18-pin `0.5 mm` Adafruit EYESPI ZIF FPC — `Hirose FH12-18S-0.5SH`):** Compatible with Adafruit `#4311` (2.0" IPS ST7789, mounts flush in `35.5 × 59.2 mm` front bay) & `#2090` (2.8" Cap-Touch over flex cable); wired `EYE1:+3V3, EYE2:LCD_BL, EYE3:GND, EYE4:LCD_SCK, EYE5:LCD_MOSI, EYE7:LCD_DC, EYE8:LCD_RST, EYE9:LCD_CS, EYE13:I2C_SCL, EYE14:I2C_SDA` (Hirose pads `18..1` matched to Adafruit bottom-contact handedness!)
- **Sub-GHz (`J8`, 8-pin keyed horizontal SMD JST-PH 2.0 mm):** `1:GND, 2:+3V3_RF, 3:CC_GDO0, 4:CC_CS, 5:QSPI_SCK, 6:QSPI_D0, 7:QSPI_D1, 8:CC_GDO2`
- **NFC (`J9`, 7-pin keyed horizontal SMD JST-PH 2.0 mm):** `1:+3V3_RF, 2:GND, 3:QSPI_SCK, 4:QSPI_D1, 5:QSPI_D0, 6:NFC_CS, 7:NFC_IRQ`
- **LF RFID (`J6`, 6-pin keyed horizontal SMD JST-PH 2.0 mm):** `1:+3V3_RF, 2:GND, 3:LF_SHD, 4:LF_MOD, 5:LF_DEMOD, 6:LF_CLK`
- **SPI Camera (`J10`, 6-pin keyed horizontal SMD JST-PH 2.0 mm, Arducam Mega 3MP/5MP):** `1:+3V3, 2:GND, 3:QSPI_SCK, 4:QSPI_D1(MISO), 5:QSPI_D0(MOSI), 6:CAM_CS`
- **C5 Recovery USB (`J7`, 3-pin keyed horizontal SMD JST-PH 2.0 mm):** `1:C5_USB_DM, 2:C5_USB_DP, 3:GND`
- **Speaker (`J11`, 2-pin keyed horizontal SMD JST-PH 2.0 mm):** `1:OUTP, 2:OUTN` (4 Ω / 8 Ω 1–3 W mini speaker driven by `MAX98357A`)
- **LiPo Battery (`J2`, 2-pin keyed horizontal SMD JST-PH 2.0 mm):** `1:VBATT (+), 2:GND (-)`
- **Qwiic / STEMMA QT (`J12`, 4-pin horizontal SMD JST-SH 1.0 mm):** `1:GND, 2:+3V3, 3:I2C_SDA, 4:I2C_SCL` (plug-in I²C expansion port)

## 5. Verification summary

- **KiCad 9 ERC (`kicad-cli sch erc`):** **0 errors** across all 7 hierarchical schematic sheets.
- **Footprint & pad audit:** **200 / 200 components** verified 1-to-1 against KiCad 9 footprints (including custom `wmt:ESP32-C5-WROOM-1U`, `Package_LGA:LGA-28_5.2x3.8mm_P0.5mm` for `BNO085`, `16× WS2812B-2020`, and `JST-SH` Qwiic).
- **ngspice simulations (`hardware/sim/spice_report.md`):** 7 simulations verified — EN/BOOT RC timing & `1k` contention protection, 38 kHz IR TX (`88.8 mA` peak, `0 µA` Hi-Z leakage), 400 kHz I2C bus (`2.2 kΩ` pull-ups), TPS63020 `3.30 V` divider & `1.5 µH / 3×22 µF` LC filter (`−75.9 dB @ 2.5 MHz`), BQ25895 `TS` & `STAT`, USB 2.0 FS `22 Ω` termination, and **40 MHz 4-bit QSPI** bus SI (`2.06 ns` rise time, `0.9%` overshoot across 4 loads).
