# SunEnergyXT 500 Series API Documentation

## Overview

The SunEnergyXT 500 Series inverter provides a simple HTTP API for monitoring and controlling its operations. This document describes the API endpoints, request/response formats, and usage examples.

## API Endpoints

### 1. Read Status Data

**Endpoint:** `/read`

**Method:** `GET`

**Description:** Retrieves the current status and operational data from the inverter.

**Request Example:**

```http
GET http://{inverter_ip}/read
```

**Response Format:**

```json
{
  "state": {
    "reported": {
      "WS": "string",      // Wi-Fi network name
      "WR": "string",      // Wi-Fi signal strength
      "ST": "string",      // System status
      "IW": 1234,          // Total input power (W)
      "OP": 1200,          // Total output power (W)
      "PV": 1234,          // Total PV input power (W)
      "PV1": 300,          // PV string 1 power (W)
      "PV2": 310,          // PV string 2 power (W)
      "PV3": 315,          // PV string 3 power (W)
      "PV4": 309,          // PV string 4 power (W)
      "II1": 1.5,          // PV string 1 input current (A)
      "II2": 1.6,          // PV string 2 input current (A)
      "II3": 1.5,          // PV string 3 input current (A)
      "II4": 1.6,          // PV string 4 input current (A)
      "VP1": 200.5,        // PV string 1 input voltage (V)
      "VP2": 201.0,        // PV string 2 input voltage (V)
      "VP3": 200.8,        // PV string 3 input voltage (V)
      "VP4": 201.2,        // PV string 4 input voltage (V)
      "GP": 100,           // Grid port power (W)
      "LP": 1100,          // Load port power (W)
      "GD1": 12345,        // Today's grid charge energy (kwh)
      "GD2": 67890,        // Today's grid feed-in energy (kwh)
      "LD": 54321,         // Today's off-grid output energy (kwh)
      "SC": 95,            // System battery level (%)
      "SC0": 90,           // Head unit battery level (%)
      "SC1": 92,           // Expansion unit 1 battery level (%)
      "SC2": 94,           // Expansion unit 2 battery level (%)
      "SC3": 96,           // Expansion unit 3 battery level (%)
      "SC4": 98,           // Expansion unit 4 battery level (%)
      "SC5": 100,          // Expansion unit 5 battery level (%)
      "ON": "online",      // Number of online battery packs
      "ES": "normal",      // Firmware version (Wi-Fi unit)
      "BS0": "normal",     // Firmware version (BMS 0)
      "BS1": "normal",     // Firmware version (BMS 1)
      "BS2": "normal",     // Firmware version (BMS 2)
      "BS3": "normal",     // Firmware version (BMS 3)
      "BS4": "normal",     // Firmware version (BMS 4)
      "BS5": "normal",     // Firmware version (BMS 5)
      "AS": "normal",      // Firmware version (AC unit)
      "DS": "normal",      // Firmware version (DC unit)
      "SN": "1234567890",  // System host serial number
      "MS": "SunEnergyXT", // Meter status
      "GS": 1000,           // System grid port power setpoint (W)
      "IS": 500,            // System maximum inverter power setpoint (W)
      "SI": 10,             // System minimum discharge SOC (%)
      "SA": 95,             // System maximum charge SOC (%)
      "SO": 20,             // System load port discharge SOC limit (%)
      "PT": 60,             // System auto-shutdown time (min)
      "LM": 1,              // Local mode switch (0=off, 1=on)
      "MM": 0,              // Local zero feed-in mode switch (0=off, 1=on)
      "PM": 1,              // Parallel mode switch (0=off, 1=on)
      "MD": "SunEnergyXT 500", // Local meter data format
      "TZ": "UTC+8"         // System time zone
    }
  }
}
```

### 2. Write Configuration Data

**Endpoint:** `/write`

**Method:** `POST`

**Description:** Writes configuration settings to the inverter.

**Request Format:**

```json
{
  "state": {
    "<parameter_key>": <value>
  }
}
```

**Response Format:**

```json
{
  "status": "success"  // or "error"
}
```

## Supported Parameters

### Read-Only Parameters

| Parameter | Description | Unit |
|-----------|-------------|------|
| WS | Wi-Fi network name | - |
| WR | Wi-Fi signal strength | dB |
| ST | System status | - |
| IW | Total input power | W |
| OP | Total output power | W |
| PV | Total PV input power | W |
| PV1 | PV string 1 power | W |
| PV2 | PV string 2 power | W |
| PV3 | PV string 3 power | W |
| PV4 | PV string 4 power | W |
| II1 | PV string 1 input current | A |
| II2 | PV string 2 input current | A |
| II3 | PV string 3 input current | A |
| II4 | PV string 4 input current | A |
| VP1 | PV string 1 input voltage | V |
| VP2 | PV string 2 input voltage | V |
| VP3 | PV string 3 input voltage | V |
| VP4 | PV string 4 input voltage | V |
| GP | Grid port power | W |
| LP | Load port power | W |
| GD1 | Today's grid charge energy | kwh |
| GD2 | Today's grid feed-in energy | kwh |
| LD | Today's off-grid output energy | kwh |
| SC | System battery level | % |
| SC0 | Head unit battery level | % |
| SC1 | Expansion unit 1 battery level | % |
| SC2 | Expansion unit 2 battery level | % |
| SC3 | Expansion unit 3 battery level | % |
| SC4 | Expansion unit 4 battery level | % |
| SC5 | Expansion unit 5 battery level | % |
| ON | Number of online battery packs | - |
| ES | Firmware version (Wi-Fi unit) | - |
| BS0 | Firmware version (BMS 0) | - |
| BS1 | Firmware version (BMS 1) | - |
| BS2 | Firmware version (BMS 2) | - |
| BS3 | Firmware version (BMS 3) | - |
| BS4 | Firmware version (BMS 4) | - |
| BS5 | Firmware version (BMS 5) | - |
| AS | Firmware version (AC unit) | - |
| DS | Firmware version (DC unit) | - |
| SN | System host serial number | - |
| MS | Meter status | - |

### Read-Write Parameters

| Parameter | Description | Unit | Range | Step |
|-----------|-------------|------|-------|------|
| GS | System grid port power setpoint | W | -2400 to 2400 | 10 |
| IS | System maximum inverter power setpoint | W | 1 to 2400 | 10 |
| SI | System minimum discharge SOC | % | 1 to 30 | 1 |
| SA | System maximum charge SOC | % | 70 to 100 | 1 |
| SO | System load port discharge SOC limit | % | 1 to 30 | 1 |
| PT | System auto-shutdown time | min | 30 to 1440 | 1 |
| LM | Local mode switch | - | 0 (off) to 1 (on) | - |
| MM | Local zero feed-in mode switch | - | 0 (off) to 1 (on) | - |
| PM | Parallel mode switch | - | 0 (off) to 1 (on) | - |
| MD | Local meter data format | - | String | - |
| TZ | System time zone | - | String | - |
| RT | System restart (trigger) | - | 1 (trigger) | - |

## Usage Examples

### Example 1: Read Inverter Status

**Request:**

```http
GET http://192.168.1.100/read
```

**Response:**

```json
{
  "state": {
    "reported": {
      "WS": "normal",
      "WR": "grid_tie",
      "ST": "2024-01-20 12:00:00",
      "IW": 1500,
      "OP": 1450,
      "PV": 1500,
      "PV1": 375,
      "PV2": 375,
      "PV3": 375,
      "PV4": 375,
      "II1": 1.8,
      "II2": 1.8,
      "II3": 1.8,
      "II4": 1.8,
      "VP1": 208.3,
      "VP2": 208.5,
      "VP3": 208.2,
      "VP4": 208.4,
      "GP": 1450,
      "LP": 0,
      "GD1": 54321,
      "GD2": 123456,
      "LD": 98765,
      "SC": 98,
      "SC0": 95,
      "SC1": 96,
      "SC2": 97,
      "SC3": 98,
      "SC4": 99,
      "SC5": 100,
      "ON": "online",
      "ES": "normal",
      "BS0": "normal",
      "BS1": "normal",
      "BS2": "normal",
      "BS3": "normal",
      "BS4": "normal",
      "BS5": "normal",
      "AS": "normal",
      "DS": "normal",
      "SN": "SEXT-500-12345",
      "MS": "SunEnergyXT",
      "GS": 1000,
      "IS": 500,
      "SI": 10,
      "SA": 95,
      "SO": 20,
      "PT": 60,
      "LM": 1,
      "MM": 0,
      "PM": 1,
      "MD": "SunEnergyXT 500",
      "TZ": "UTC+8"
    }
  }
}
```

### Example 2: Set Grid Power Setting

**Request:**

```http
POST http://192.168.1.100/write
Content-Type: application/json

{
  "state": {
    "GS": 1200
  }
}
```

**Response:**

```json
{
  "status": "success"
}
```

### Example 3: Restart Inverter

**Request:**

```http
POST http://192.168.1.100/write
Content-Type: application/json

{
  "state": {
    "RT": 1
  }
}
```

**Response:**

```json
{
  "status": "success"
}
```

## Error Handling

### Common Errors

| Status Code | Description |
|-------------|-------------|
| 400 | Bad Request - Invalid JSON format or parameter |
| 403 | Forbidden - Access denied |
| 404 | Not Found - Endpoint not available |
| 500 | Internal Server Error - Inverter error |

### Error Response Example

```json
{
  "status": "error",
  "message": "Invalid parameter value"
}
```

## Integration with Home Assistant

The SunEnergyXT 500 Series Home Assistant integration uses this API to:

1. **Read data** every 3 seconds using the `/read` endpoint
2. **Write data** when users adjust settings through the UI
3. **Control the inverter** through buttons, switches, and number entities

## Rate Limiting

- The inverter may have rate limiting on API requests
- The Home Assistant integration uses a 3-second polling interval
- Avoid making more frequent requests to prevent overloading the inverter

## Security Considerations

- The API uses HTTP (not HTTPS) - use it only on trusted local networks
- There is no authentication mechanism - restrict access to the inverter's IP
- Avoid exposing the inverter to the public internet

## Troubleshooting

### API Not Responding

1. Check if the inverter is powered on
2. Verify the IP address is correct
3. Ensure the inverter is connected to the network
4. Check if the inverter's web server is running

### Invalid Response

1. Verify the inverter firmware is up to date
2. Check if the API format has changed
3. Restart the inverter if necessary

## Firmware Compatibility

This API documentation is based on SunEnergyXT 500 Series firmware version 1.0.0. API formats may change in future firmware versions.

## Support

For API-related issues, please contact SunEnergyXT support or refer to the inverter's user manual.