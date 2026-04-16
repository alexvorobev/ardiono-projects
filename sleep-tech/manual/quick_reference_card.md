# Quick Reference Card -- Bedroom Climate Controller

## Pin Connections

| ESP32 Pin | Connects To | Wire Color | Function |
|-----------|-------------|------------|----------|
| 3.3V | AHT20 VCC, Top + rail | Red | Sensor power |
| VIN/5V | Bottom + rail, R2, C2+ | Red | IR LED power |
| GND | All - rails, Q1 emitter, LED cathodes, AHT20 GND, C1, C2- | Black | Common ground |
| GPIO21 | AHT20 SDA | Yellow | I2C data |
| GPIO22 | AHT20 SCL | Green | I2C clock |
| GPIO4 | R1 (1K) to Q1 base | Orange | IR transmit signal |
| GPIO2 | R3 (120 Ohm) to D2 green LED | White | WiFi status LED |
| GPIO15 | R4 (33 Ohm) to D3 blue LED | Blue | AC state LED |

## Component Reference

| Ref | Component | Value/Type |
|-----|-----------|------------|
| U1 | ESP32-WROOM-32 DevKit | 30-pin, 3.3V logic |
| U2 | AHT20 Sensor Module | I2C addr 0x38 |
| Q1 | S8050 NPN Transistor | E-B-C (flat side facing you: left-center-right) |
| D1a, D1b | IR LED 940nm | Long leg = anode (+) |
| D2 | Green LED 3mm | WiFi status |
| D3 | Blue LED 3mm | AC state |
| R1 | 1K Ohm | Brown-Black-Red-Gold |
| R2 | 33 Ohm | Orange-Orange-Black-Gold |
| R3 | 120 Ohm | Brown-Red-Brown-Gold |
| R4 | 33 Ohm | Orange-Orange-Black-Gold |
| C1a, C1b | 100nF Ceramic | Marked "104", no polarity |
| C2 | 10uF Electrolytic | Stripe = negative leg |

## LED Status Indicators

| LED | Color | Behavior | Meaning |
|-----|-------|----------|---------|
| D2 | Green | Solid ON | WiFi connected |
| D2 | Green | Blinking (1 Hz) | WiFi connecting/reconnecting |
| D2 | Green | OFF | WiFi disabled or failed |
| D3 | Blue | Solid ON | AC is turned ON |
| D3 | Blue | OFF | AC is turned OFF |

## Firmware Configuration (edit in main.ino)

| Setting | Default | Description |
|---------|---------|-------------|
| WIFI_SSID | "your_wifi" | Your WiFi network name |
| WIFI_PASSWORD | "your_password" | Your WiFi password |
| HTTP_ENDPOINT | "http://example.com/api/climate" | Server URL for POST |
| POST_INTERVAL_MS | 30000 | How often to send data (30s) |
| SENSOR_READ_INTERVAL_MS | 5000 | How often to read sensor (5s) |
| TEMP_THRESHOLD_HIGH | 27.0 | Turn AC ON above this temp (C) |
| TEMP_THRESHOLD_LOW | 25.0 | Turn AC OFF below this temp (C) |
| HUM_THRESHOLD_HIGH | 70.0 | Turn AC ON above this humidity (%) |
| HUM_THRESHOLD_LOW | 60.0 | Turn AC OFF below this humidity (%) |
| MIN_AC_CYCLE_MS | 180000 | Minimum time between AC toggles (3 min) |

## Common Fixes

| Problem | Quick Fix |
|---------|-----------|
| Board not detected | Install CP2102/CH340 driver |
| Upload fails | Hold BOOT button during upload |
| Sensor returns NaN | Check I2C wiring (yellow=SDA to GPIO21, green=SCL to GPIO22) |
| IR not working | Verify IR LEDs point at AC unit; check protocol setting |
| WiFi drops often | Move device closer to router; check RSSI in Serial Monitor |
| Temperature reads high | Move AHT20 away from ESP32 with longer wires |

## Serial Monitor

- Baud rate: **115200**
- Output format: `[LEVEL] context: value`
- Levels: BOOT, DATA, EVENT, WARN, ERROR
