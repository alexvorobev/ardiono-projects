# Pin Mapping - Bedroom Climate Controller

## MCU: ESP32-WROOM-32 Clone DevKit (30-pin)

### Pin Assignment Table

| GPIO | Mode | Connected To | Ref | Signal | Notes |
|------|------|-------------|-----|--------|-------|
| GPIO21 | I2C SDA | AHT20 SDA | U2 | I2C Data | Default ESP32 I2C SDA. Module has onboard pull-ups. |
| GPIO22 | I2C SCL | AHT20 SCL | U2 | I2C Clock | Default ESP32 I2C SCL. Module has onboard pull-ups. |
| GPIO4 | OUTPUT | IR LED transistor base (via R1) | Q1/D1 | IR TX signal | RMT peripheral channel 0. Through 1K base resistor to S8050. |
| GPIO2 | OUTPUT | Green LED (via R3) | D2 | WiFi status | Onboard LED on most ESP32 DevKits is also on GPIO2. External LED parallels it. |
| GPIO15 | OUTPUT | Blue LED (via R4) | D3 | AC state | HIGH = AC is currently ON |

### ESP32 Pin Usage Notes

**Used Pins: 5 of 34 GPIO**

| Resource | Pins Used | Total Available |
|----------|-----------|-----------------|
| I2C | GPIO21, GPIO22 | 1 bus (can remap) |
| Digital Output | GPIO4, GPIO2, GPIO15 | Many available |
| WiFi | Internal (no pin needed) | Built-in |
| USB-UART | GPIO1 (TX0), GPIO3 (RX0) | Reserved for programming/debug |

### Pins Deliberately Avoided

| Pin | Reason |
|-----|--------|
| GPIO0 | Boot mode select - pulling LOW enters flash mode |
| GPIO1 (TX0) | USB-UART TX - needed for Serial debug |
| GPIO3 (RX0) | USB-UART RX - needed for Serial debug |
| GPIO6-11 | Connected to onboard SPI flash - DO NOT USE |
| GPIO12 | Boot mode strapping pin - HIGH at boot causes flash voltage error on some boards |
| GPIO34-39 | Input-only pins - cannot be used for output |

### I2C Bus Devices

| Address | Device | Ref |
|---------|--------|-----|
| 0x38 | AHT20 Temp/Humidity Sensor | U2 |

No address conflicts. Bus has capacity for additional I2C devices if needed.

### Power Distribution

| Rail | Source | Devices |
|------|--------|---------|
| 5V | USB input via ESP32 DevKit VIN/5V pin | IR LED circuit (via Q1 transistor from 5V pin) |
| 3.3V | ESP32 onboard AMS1117-3.3 LDO | AHT20 sensor, status LEDs (via GPIO) |

### IR Transmitter Circuit Detail

```
ESP32 GPIO4 ---[R1 1K]--- Q1 Base
                          Q1 Emitter --- GND
                          Q1 Collector --- D1a Cathode
                          D1a Anode --- D1b Cathode
                          D1b Anode --- [R2 33 Ohm] --- 5V
```

Two IR LEDs in series, driven by NPN transistor from 5V rail.
GPIO4 chosen for RMT (Remote Control Transceiver) peripheral compatibility.
