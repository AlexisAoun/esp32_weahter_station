# Protocol Specification: Atmospheric Sensor Broadcaster

This document defines the BLE advertising format and data encoding for the "Test sensor" device. Use this as a reference when developing the workstation listener.

## 1. BLE Advertising Overview
- **Device Name**: `Test sensor`
- **Mode**: Non-connectable Broadcaster (`BLE_GAP_CONN_MODE_NON`)
- **Advertising Interval**: 500ms - 510ms
- **Manufacturer ID**: `0xFFFF` (Used for custom data packing)

## 2. Packet Structure
The sensor data is transmitted in the **Manufacturer Specific Data** field of the primary advertisement packet.

| Offset | Field | Length | Type | Description |
| :--- | :--- | :--- | :--- | :--- |
| 0 | Company ID | 2 Bytes | uint16 | Fixed value: `0xFFFF` |
| 2 | Temperature | 2 Bytes | int16 | Signed temperature (Little-Endian) |
| 4 | Pressure | 2 Bytes | uint16 | Unsigned pressure (Little-Endian) |
| 6 | Humidity | 2 Bytes | uint16 | Unsigned humidity (Little-Endian) |

## 3. Data Interpretation & Scaling
The raw values are packed as integers to avoid floating-point overhead. The workstation must apply the following scaling factors to retrieve the original units.

### Temperature (Celsius)
- **Formula**: `Value / 100.0`
- **Range**: -327.68 to 327.67 °C
- **Example**: `0x070F` (1807) → **18.07 °C**

### Pressure (Pascal)
- **Formula**: `Value * 10.0`
- **Range**: 0 to 655,350 Pa
- **Example**: `0x275B` (10075) → **100,750 Pa** (1007.5 hPa)

### Humidity (%)
- **Formula**: `Value / 10.0`
- **Range**: 0 to 6553.5 %
- **Example**: `0x0150` (336) → **33.6 %**

## 4. Example Decode Logic (Python/Pseudocode)
```python
import struct

def decode_mfg_data(hex_str):
    # Example hex: "0f 07 5b 27 50 01" (Excludes Company ID 0xFFFF)
    raw_data = bytes.fromhex(hex_str.replace(" ", ""))
    
    # Unpack Little-Endian: h (int16), H (uint16), H (uint16)
    temp_raw, press_raw, hum_raw = struct.unpack('<hHH', raw_data)
    
    return {
        "temperature_c": temp_raw / 100.0,
        "pressure_pa": press_raw * 10.0,
        "humidity_pct": hum_raw / 10.0
    }
```

## 5. Metadata Location
The following fields are located in the **Scan Response** packet to save space in the primary advertisement:
- **Complete Local Name**: "Test sensor"
- **Appearance**: `0x0200` (Generic Tag)
- **TX Power Level**: Auto-calculated by controller
