# Bedroom Climate Controller

> An ESP32-based device that monitors bedroom temperature and humidity, automatically controls an air conditioner via IR signals, and reports climate data to a remote HTTP server.

## What You'll Build

A smart bedroom climate controller that sits on your nightstand or shelf, pointed at your air conditioner. It continuously monitors temperature and humidity using an AHT20 sensor, and when conditions exceed your configured thresholds, it sends IR signals to turn your AC on or off automatically. It also sends climate metrics to your server via WiFi and can accept remote on/off commands through the HTTP response. Built entirely from cheap Chinese components available on AliExpress, this is a practical smart-home device for anyone who wants automated climate control without buying expensive commercial solutions.

## Project Status

- [x] Hardware design complete
- [x] Design validated
- [x] Assembly manual ready
- [x] Firmware ready

## Estimated Cost

**Total BOM: ~$7 USD** (all components available on AliExpress)

## Quick Start

1. Buy parts -- see [Parts Checklist](manual/assembly_manual.md#parts-checklist)
2. Assemble hardware -- see [Assembly Manual](manual/assembly_manual.md)
3. Upload firmware -- see [Software README](firmware/README_software.md)

## Project Structure

```
design/
    components.json          # Full BOM with purchase links
    pin_mapping.md           # GPIO assignment table
    wiring_diagram.md        # Connection diagrams
    design_notes.md          # Design rationale
firmware/
    main.ino                 # Arduino sketch (ESP32)
    libraries.txt            # Required libraries
    README_software.md       # Upload instructions
manual/
    assembly_manual.md       # Step-by-step build guide
    quick_reference_card.md  # Pin/component cheat sheet
validation/
    validation_report.md     # Hardware safety review
```

## Validation Notes

Design passed validation with 3 informational warnings (no critical issues):

1. **WARN-001 -- IR resistor R2 power margin**: The 33 Ohm current-limiting resistor for the IR LEDs dissipates 0.21W, close to the 0.25W rating of a 1/4W resistor. This is safe because IR signals are short pulsed bursts (not continuous). For extra margin, substitute a 1/2W resistor (same cost).

2. **WARN-002 -- GPIO15 is a boot strapping pin**: GPIO15 must be LOW at boot for normal UART debug output. The LED circuit naturally pulls it LOW through the resistor and LED to ground, so boot behavior is correct. Do not add pull-up resistors to this pin.

3. **WARN-003 -- GPIO2 boot behavior**: GPIO2 is also a strapping pin. The external green LED circuit safely pulls it LOW at boot. The onboard LED on many ESP32 DevKits shares GPIO2, so both LEDs will illuminate together -- this is expected.

## Hardware Overview

| Component | Description | Cost |
|-----------|-------------|------|
| ESP32-WROOM-32 Clone | Main controller with WiFi | $3.00 |
| AHT20 Sensor Module | Temperature and humidity (I2C) | $0.50 |
| IR LED 940nm x2 | Sends AC control signals | $0.10 |
| S8050 NPN Transistor | Drives IR LEDs from 5V rail | $0.02 |
| Resistors (4x) | Current limiting and bias | $0.04 |
| Status LEDs (green + blue) | WiFi and AC state indicators | $0.04 |
| Capacitors (3x) | Decoupling | $0.04 |
| Breadboard + wires | Prototyping platform | $1.60 |
| USB cable + adapter | Power and programming | $1.50 |

**Power**: USB 5V/1A wall adapter (any phone charger). Peak consumption ~340mA.

## Key Features

- **Local threshold control** with hysteresis (configurable temperature and humidity thresholds)
- **Compressor protection** with minimum 3-minute cycle time between AC toggles
- **HTTP POST** of climate metrics (temperature, humidity, AC state, RSSI, uptime)
- **Remote commands** parsed from HTTP response (on/off/auto)
- **Auto WiFi reconnect** with local control continuing during disconnection
- **Coolix IR protocol** by default (covers Midea, Gree, Haier, AUX, and many Chinese AC brands)
- **Changeable AC protocol** via firmware configuration (Samsung, Daikin, Mitsubishi, etc.)

## Key Libraries

| Library | Purpose |
|---------|---------|
| Adafruit AHTX0 | AHT20 temperature/humidity sensor driver |
| IRremoteESP8266 | IR protocol encoding and transmission |
| ArduinoJson | JSON serialization for HTTP payloads |
| WiFi (built-in) | ESP32 WiFi connectivity |
| HTTPClient (built-in) | HTTP POST requests |
