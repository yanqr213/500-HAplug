# SunEnergyXT 500 HA Plug Test

[![GitHub Release][releases-shield]][releases]
[![GitHub Activity][commits-shield]][commits]
[![License][license-shield]](LICENSE)

## Language / Sprache / 语言

- [Deutsch](README.md) (default)
- [中文](README.zh.md)
- [English](README.en.md)

## Introduction

SunEnergyXT 500 HA Plug Test is a custom integration for Home Assistant that allows you to monitor and control SunEnergyXT 500 series inverters.

## Features

- Monitor real-time status and data of the inverter
- Control various modes and settings of the inverter
- Adjust parameters of the inverter
- Support automatic device discovery via Zeroconf

## Installation

### Install via HACS (Recommended)

1. Open HACS in Home Assistant
2. Click the three dots in the top right corner and select "Custom repositories"
3. Enter the repository address: https://github.com/yanqr213/500-HAplug
4. Select "Integration" as the category
5. Click "Add"
6. Search for "SunEnergyXT 500 HA Plug Test"
7. Click "Download"
8. Restart Home Assistant

### Manual Installation

1. Download the latest [release package](https://github.com/yanqr213/500-HAplug/releases)
2. Extract to `config/custom_components/` directory
3. Ensure the directory structure is `config/custom_components/sunenergyxt_test/`
4. Restart Home Assistant

#### Final Directory Structure Example

```
custom_components
    ├── sunenergyxt_test
        ├── __init__.py
        ├── button.py
        ├── config_flow.py
        ├── const.py
        ├── coordinator.py
        ├── manifest.json
        ├── number.py
        ├── sensor.py
        ├── switch.py
        ├── text.py
        └── translations
            ├── de.json
            ├── en.json
            └── zh-Hans.json
```

## Configuration

1. In Home Assistant, go to "Configuration" > "Devices & Services"
2. Click "+ Add Integration"
3. Search for "SunEnergyXT 500 HA Plug Test"
4. Follow the prompts to complete the configuration process
   - Enter the IP address of the inverter
   - Enter the serial number of the inverter

## Entity Description

### Sensor

| Entity ID | Name | Unit | Description |
|-----------|------|------|-------------|
| WS | Wi-Fi SSID | - | Wi-Fi network name |
| WR | Wi-Fi Signal Strength | dB | Wi-Fi signal strength |
| ST | System Status | - | System status |
| IW | System Total Input Power | W | Total input power |
| OP | System Total Output Power | W | Total output power |
| PV | PV Total Input Power | W | Total PV input power |
| PV1 | PV 1 Input Power | W | PV string 1 power |
| PV2 | PV 2 Input Power | W | PV string 2 power |
| PV3 | PV 3 Input Power | W | PV string 3 power |
| PV4 | PV 4 Input Power | W | PV string 4 power |
| II1 | PV 1 Input Current | A | PV string 1 input current |
| II2 | PV 2 Input Current | A | PV string 2 input current |
| II3 | PV 3 Input Current | A | PV string 3 input current |
| II4 | PV 4 Input Current | A | PV string 4 input current |
| VP1 | PV 1 Input Voltage | V | PV string 1 input voltage |
| VP2 | PV 2 Input Voltage | V | PV string 2 input voltage |
| VP3 | PV 3 Input Voltage | V | PV string 3 input voltage |
| VP4 | PV 4 Input Voltage | V | PV string 4 input voltage |
| GP | System Grid Port Power | W | Grid port power |
| LP | System Load Port Power | W | Load port power |
| GD1 | Today's Grid Charge Energy | kwh | Today's grid charge energy |
| GD2 | Today's Grid Feed-in Energy | kwh | Today's grid feed-in energy |
| LD | Today's Off-grid Output Energy | kwh | Today's off-grid output energy |
| SC | System Battery Level | % | System battery level |
| SC0 | Head storage | % | Head unit battery level |
| SC1 | Expansion storage 1 | % | Expansion unit 1 battery level |
| SC2 | Expansion storage 2 | % | Expansion unit 2 battery level |
| SC3 | Expansion storage 3 | % | Expansion unit 3 battery level |
| SC4 | Expansion storage 4 | % | Expansion unit 4 battery level |
| SC5 | Expansion storage 5 | % | Expansion unit 5 battery level |
| ON | System Battery Pack Online Count | - | Number of online battery packs |
| ES | Firmware Version (Wi-Fi) | - | Firmware version (Wi-Fi unit) |
| BS0 | Firmware Version (BMS 0) | - | Firmware version (BMS 0) |
| BS1 | Firmware Version (BMS 1) | - | Firmware version (BMS 1) |
| BS2 | Firmware Version (BMS 2) | - | Firmware version (BMS 2) |
| BS3 | Firmware Version (BMS 3) | - | Firmware version (BMS 3) |
| BS4 | Firmware Version (BMS 4) | - | Firmware version (BMS 4) |
| BS5 | Firmware Version (BMS 5) | - | Firmware version (BMS 5) |
| AS | Firmware Version (AC Unit) | - | Firmware version (AC unit) |
| DS | Firmware Version (DC Unit) | - | Firmware version (DC unit) |
| SN | System Host SN | - | System host serial number |
| MS | Meter Status | - | Meter status |

### Number

| Entity ID | Name | Unit | Range | Step | Description |
|-----------|------|------|-------|------|-------------|
| GS | System Grid Port Power Setpoint | W | -2400 to 2400 | 10 | System grid port power setpoint |
| IS | System Max Inverter Power Setpoint | W | 1 to 2400 | 10 | System maximum inverter power setpoint |
| SI | System Discharge Limit | % | 1 to 30 | 1 | System minimum discharge SOC |
| SA | System Charge Limit | % | 70 to 100 | 1 | System maximum charge SOC |
| SO | System Load Port Discharge Limit| % | 1 to 30 | 1 | System load port discharge SOC limit |
| PT | System Auto-Shutdown Time Setting | min | 30 to 1440 | 1 | System auto-shutdown time |
| MG | Maximum grid-connected output power | W | 1 to 2400 | 1 | Maximum grid-connected output power |

### Button

| Entity ID | Name | Description |
|-----------|------|-------------|
| RT | System Restart | Restart the system |

### Switch

| Entity ID | Name | Description |
|-----------|------|-------------|
| LM | Local Mode | Local mode switch |
| MM | Local Zero Feed-in Mode | Local zero feed-in mode switch |
| PM | Parallel Mode | Parallel mode switch |
| LFB | Load priority switch | Load priority switch |
| LPS | Off-grid output switch | Off-grid output switch |

### Text

| Entity ID | Name | Description |
|-----------|------|-------------|
| MD | Local Meter Data Format | Local meter data format |
| TZ | System Time Zone | System time zone |

## Troubleshooting

### Device Not Found

- Ensure the inverter is powered on and connected to the network
- Ensure Home Assistant and the inverter are on the same network segment
- Try manually entering the inverter's IP address

### Data Update Issues

- Check if the network connection is stable
- Check if the inverter is working normally
- Try restarting the inverter and Home Assistant

## Contribution

Contributions are welcome! Please submit issues or pull requests on [GitHub](https://github.com/yanqr213/500-HAplug).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

[releases-shield]: https://img.shields.io/github/release/yanqr213/500-HAplug.svg
[releases]: https://github.com/yanqr213/500-HAplug/releases
[commits-shield]: https://img.shields.io/github/commit-activity/y/yanqr213/500-HAplug.svg
[commits]: https://github.com/yanqr213/500-HAplug/commits/main
[license-shield]: https://img.shields.io/github/license/yanqr213/500-HAplug.svg