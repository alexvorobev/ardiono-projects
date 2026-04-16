# Design Notes - Bedroom Climate Controller

## 1. Design Rationale

### MCU Selection: ESP32-WROOM-32 Clone
The device requires WiFi for HTTP POST/GET communication with a remote server. The ESP32 is the natural choice per project policy (~$3 on AliExpress). It provides:
- Built-in WiFi (no external module needed)
- Sufficient GPIO for all peripherals
- RMT peripheral for precise IR signal generation
- 520KB SRAM (ample for HTTP JSON payloads)
- Arduino framework support via ESP32 Arduino Core

### Sensor: AHT20 over DHT22
Per the component philosophy, AHT20 is preferred over DHT22:
- **Cost**: $0.50 vs $3.00
- **Accuracy**: +/-0.3C vs +/-0.5C for temperature; +/-2% vs +/-2-5% for humidity
- **Interface**: I2C (only 2 shared wires) vs DHT proprietary one-wire protocol
- **Reliability**: No timing-critical bit-banging needed (DHT22 is notorious for read failures)
- **ESP32 compatibility**: I2C works perfectly at 3.3V; DHT timing can be unreliable on ESP32 dual-core

### IR Transmitter: Transistor-driven LED pair
- ESP32 GPIO can only source ~12mA safely. IR LEDs need 50-80mA for adequate range.
- S8050 NPN transistor acts as a switch, drawing power from the 5V rail.
- Two IR LEDs in series provide better angular coverage and range (important for hitting the AC unit's IR receiver from across the room).
- ESP32's RMT (Remote Control Transceiver) peripheral generates precise IR timing without CPU involvement.

### Status LEDs
- Green LED on GPIO2: doubles as WiFi connection indicator. GPIO2 also controls the onboard LED on most ESP32 DevKits, providing dual indication.
- Blue LED on GPIO15: AC state indicator. Blue chosen to visually distinguish from WiFi status at a glance.

## 2. Power Analysis

| Component | Typical (mA) | Peak (mA) | Duty Cycle |
|-----------|-------------|-----------|------------|
| ESP32 (WiFi active) | 80 | 240 | Continuous with modem sleep between transmissions |
| AHT20 | 0.25 | 0.25 | Continuous |
| IR LEDs (transmitting) | 0 | 79 | <1% (short bursts only) |
| Green LED | 10.8 | 10.8 | Continuous when WiFi connected |
| Blue LED | 9 | 9 | Continuous when AC is ON |

**Typical steady-state**: ~100mA (WiFi modem-sleep + LEDs)
**Peak burst**: ~340mA (WiFi TX + IR burst simultaneously, very unlikely)
**With 30% margin**: ~442mA peak

A standard USB 5V/1A adapter provides 1000mA -- well over 2x the peak requirement. Safe.

## 3. IR Protocol Considerations

Most Chinese-brand air conditioners use one of these IR protocols:
- **NEC** (most common for simple remotes)
- **Samsung** 
- **Daikin**
- **Coolix** (many Midea/Gree/Haier units)
- **Mitsubishi**

The firmware will use the `IRremoteESP8266` library which supports all major AC protocols. The user will need to:
1. Capture their AC remote's IR codes using an IR receiver (optional, for advanced setup)
2. Or select their AC brand from a preconfigured list in the firmware

For the default firmware, we will implement a generic approach using the library's built-in AC protocol support. The most common Chinese AC brands (Midea, Gree, Haier, AUX) are well supported.

## 4. HTTP Communication Design

### Outbound (POST every N seconds):
```json
{
  "temperature": 25.3,
  "humidity": 62.1,
  "ac_state": true,
  "ac_mode": "auto",
  "uptime_seconds": 3600,
  "wifi_rssi": -45
}
```

### Inbound (parsed from HTTP response body):
```json
{
  "ac_command": "on" | "off" | "none",
  "temp_threshold": 26.0,
  "humidity_threshold": 70.0
}
```

If the server is unreachable, the device continues operating on its local thresholds. Remote commands are opportunistic, not required for basic operation.

## 5. Threshold Control with Hysteresis

To prevent rapid AC cycling (compressor damage and annoying noise):

- **Temperature**: Turn ON above `TEMP_THRESHOLD_HIGH` (default 27C), turn OFF below `TEMP_THRESHOLD_LOW` (default 25C). Hysteresis band = 2C.
- **Humidity**: Turn ON above `HUM_THRESHOLD_HIGH` (default 70%), turn OFF below `HUM_THRESHOLD_LOW` (default 60%). Hysteresis band = 10%.
- **Minimum cycle time**: AC state cannot change more than once every 3 minutes (protects compressor).

## 6. Known Risks and Trade-offs

### Risk: IR range/angle limitations
- **Issue**: IR LEDs have a ~30-degree beam angle. Device must point at the AC unit's IR receiver.
- **Mitigation**: Two LEDs provide wider effective angle. User should position device within 3-5 meters, aimed at the AC unit.

### Risk: AHT20 sensor placement
- **Issue**: Heat from the ESP32 chip can affect temperature readings if sensor is too close.
- **Mitigation**: Use jumper wires (10-15cm) to position AHT20 module away from the ESP32 board. Note this in assembly manual.

### Risk: WiFi reliability
- **Issue**: ESP32 WiFi can disconnect, especially with cheap clones that have marginal antenna performance.
- **Mitigation**: Firmware implements auto-reconnect with exponential backoff. Local threshold control continues operating without WiFi.

### Risk: AC protocol compatibility
- **Issue**: Not all AC units use the same IR protocol. User may need to determine their AC's protocol.
- **Mitigation**: Firmware defaults to generic Coolix protocol (covers most Chinese AC brands). Instructions provided to change protocol.

## 7. Required Libraries

| Library | Author | Purpose | Install Name |
|---------|--------|---------|-------------|
| Adafruit AHTX0 | Adafruit | AHT20 sensor driver | `Adafruit AHTX0` |
| IRremoteESP8266 | David Conran, et al | IR protocol encoding/sending for ESP32 | `IRremoteESP8266` |
| ArduinoJson | Benoit Blanchon | JSON serialization/parsing for HTTP payloads | `ArduinoJson` |
| WiFi | Espressif (built-in) | ESP32 WiFi connectivity | Built into ESP32 Arduino Core |
| HTTPClient | Espressif (built-in) | HTTP POST requests | Built into ESP32 Arduino Core |
| Wire | Arduino (built-in) | I2C communication | Built-in |

## 8. Suggested Improvements for Production Version

1. **Add IR receiver** (VS1838B, ~$0.20): Allow the device to learn IR codes from the user's existing AC remote, eliminating protocol guesswork.
2. **Add OLED display** (SSD1306 0.96", ~$1.20): Show current temperature, humidity, AC state, and WiFi status on a small screen.
3. **Add physical button**: Allow manual AC toggle without WiFi/app.
4. **Use a 3D-printed enclosure**: Protect components and provide clean mounting (wall or shelf).
5. **Add OTA updates**: ESP32 supports over-the-air firmware updates -- useful for a wall-mounted device.
6. **Add MQTT support**: For integration with Home Assistant or other smart home platforms.
7. **Use a PCB**: Move from breadboard to a custom PCB for long-term reliability. JLCPCB/PCBWAY offer 5 PCBs for ~$2.

## 9. ESP32 DevKit Pin Reference (30-pin variant)

```
                    ___________
                   |   USB     |
            3.3V --| 1      30 |-- VIN (5V)
           GND  --| 2      29 |-- GND
          GPIO15 --| 3      28 |-- GPIO13
          GPIO2  --| 4      27 |-- GPIO12
          GPIO4  --| 5      26 |-- GPIO14
         GPIO16 --| 6      25 |-- GPIO27
         GPIO17 --| 7      24 |-- GPIO26
          GPIO5 --| 8      23 |-- GPIO25
         GPIO18 --| 9      22 |-- GPIO33
         GPIO19 --|10      21 |-- GPIO32
         GPIO21 --|11      20 |-- GPIO35 (input only)
          GPIO3 --|12      19 |-- GPIO34 (input only)
          GPIO1 --|13      18 |-- GPIO39 (input only)
         GPIO22 --|14      17 |-- GPIO36 (input only)
          GPIO23 --|15      16 |-- EN (reset)
                   |___________|
```

Note: Pin numbering varies by clone manufacturer. Always verify with your specific board's silkscreen labels.
