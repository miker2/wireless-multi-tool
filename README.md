# Wireless Multi-Tool (Rev A)

Handheld universal wireless sniffer, transceiver, and sensor platform designed in **KiCad 9** (4-layer `68 × 140 mm` module-carrier PCB).

## Hardware Architecture

- **Primary MCU**: `ESP32-S3-WROOM-1-N16R8` (16 MB Flash, 8 MB Octal PSRAM, Wi-Fi #1 2.4 GHz, BLE 5, USB-C native CDC/JTAG)
- **RF Coprocessor**: `ESP32-C5-WROOM-1U-N8R8` (Wi-Fi #2 dual-band 2.4/5 GHz Wi-Fi 6, BLE 5.3, IEEE 802.15.4 Zigbee/Thread/Matter, U.FL external antenna)
- **Inter-Chip Bus**: 40 MHz 4-bit **QSPI** (160 Mbps raw) + dedicated UART0 in-circuit flasher
- **Radios (Rev A socketed breakouts)**: Sub-GHz (`CC1101` + SMA), 13.56 MHz NFC/RFID (`PN532`), 125 kHz LF RFID (`EM4095`/`RDM6300`), 38 kHz IR RX (`TSOP38238`) + 940 nm high-current IR TX (`AO3400A`)
- **UI & Storage**: 2.0" `ST7789` SPI IPS display, `TCA8418` I²C keypad scanner + 5×4 tactile switch matrix, Hirose `DM3AT` microSD (1-bit SDIO 40 MHz)
- **Media & Sensors**: `MAX98357A` I²S 3 W Class-D speaker amp, `ICS-43434` I²S MEMS microphone, `Arducam Mega` 3 MP/5 MP SPI camera header, `BNO085` 9-axis sensor-fusion IMU (`0x4A` + 32.768 kHz crystal)
- **Power**: USB-C 16P (`TUSB320LAI` CC controller + `USBLC6-2SC6` ESD), `BQ25895` 1S LiPo charger/power-path, `MAX17048` fuel gauge, `TPS63020` 3.3 V buck-boost, `AP2112K-3.3` clean RF LDO, hardware power switch (`SW5`), isolation jumpers (`JP1–JP3`), and 29 bring-up test points (`TP1–TP29`)

## Repository Layout

- `hardware/` — KiCad 9 project, 7 hierarchical schematics, custom symbol/footprint libraries (`hardware/lib/`), 4-layer PCB, and reproducible `ngspice` simulations (`hardware/sim/`)
- [`docs/design.md`](docs/design.md) — Full pin maps, I²C address table, architecture diagram, and verification summary
- [`docs/pcb_bom.csv`](docs/pcb_bom.csv) — Complete Rev A PCB & external-module BOM (all 200 components with DigiKey/Mouser links and pricing formulas)
- [`docs/devkit_bom.csv`](docs/devkit_bom.csv) — Bench prototype devkit BOM with vendor links and cost formulas (Google Sheets ready)
