# Firmware -- Bedroom Climate Controller

## Prerequisites

1. **Arduino IDE 2.x** (download from https://www.arduino.cc/en/software)
2. **ESP32 Board Support** added to Arduino IDE
3. **USB-UART driver** for your ESP32 clone (CP2102 or CH340 — check the chip near the USB port)

## Install ESP32 Board Support

1. Open Arduino IDE
2. Go to **File > Preferences**
3. In "Additional Board Manager URLs", add:
   ```
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```
4. Go to **Tools > Board > Boards Manager**
5. Search for "esp32" and install **esp32 by Espressif Systems**

## Install Required Libraries

Go to **Sketch > Include Library > Manage Libraries** and install:

| Library | Author | Search Term |
|---------|--------|-------------|
| Adafruit AHTX0 | Adafruit | "Adafruit AHTX0" |
| IRremoteESP8266 | David Conran, et al | "IRremoteESP8266" |
| ArduinoJson | Benoit Blanchon | "ArduinoJson" |

When prompted to install dependencies (e.g., Adafruit BusIO, Adafruit Unified Sensor), click "Install All".

## Configure the Firmware

Open `main.ino` and edit the **CONFIGURATION** section at the top:

### Required Changes (MUST change before first use)

| Setting | What to Change | Example |
|---------|---------------|---------|
| `WIFI_SSID` | Your WiFi network name | `"MyHomeWiFi"` |
| `WIFI_PASSWORD` | Your WiFi password | `"secretpassword123"` |
| `HTTP_ENDPOINT` | Your server URL for climate data | `"http://192.168.1.100:3000/api/climate"` |

### Optional Changes

| Setting | Default | Description |
|---------|---------|-------------|
| `SENSOR_READ_INTERVAL_MS` | 5000 | How often to read the sensor (ms) |
| `POST_INTERVAL_MS` | 30000 | How often to send data to server (ms) |
| `TEMP_THRESHOLD_HIGH` | 27.0 | Turn AC ON above this temperature (C) |
| `TEMP_THRESHOLD_LOW` | 25.0 | Turn AC OFF below this temperature (C) |
| `HUM_THRESHOLD_HIGH` | 70.0 | Turn AC ON above this humidity (%) |
| `HUM_THRESHOLD_LOW` | 60.0 | Turn AC OFF below this humidity (%) |
| `MIN_AC_CYCLE_MS` | 180000 | Minimum time between AC toggles (3 min) |
| `AC_TEMP_COOL` | 24 | Temperature to set on AC when cooling |

## Upload Instructions

1. Connect ESP32 to your computer via micro-USB data cable
2. In Arduino IDE, select:
   - **Tools > Board**: "ESP32 Dev Module"
   - **Tools > Upload Speed**: 921600
   - **Tools > Flash Frequency**: 80MHz
   - **Tools > Flash Mode**: QIO
   - **Tools > Flash Size**: 4MB
   - **Tools > Port**: select the COM/tty port that appeared when you plugged in the ESP32
3. Click the **Upload** button (right arrow icon)
4. If upload fails:
   - Hold the **BOOT** button on the ESP32 board while uploading
   - Release the BOOT button after "Connecting..." message appears
5. After upload completes, press the **EN** (reset) button on the ESP32

## Serial Monitor

1. Open **Tools > Serial Monitor**
2. Set baud rate to **115200** (bottom-right dropdown)
3. You should see output like:

```
========================================
[BOOT] Bedroom Climate Controller v1.0
========================================
[BOOT] Pins initialized.
[BOOT] AHT20 sensor found at 0x38.
[BOOT] IR transmitter initialized (Coolix protocol).
[BOOT] AC cool temperature set to: 24C
[BOOT] Connecting to WiFi: MyHomeWiFi
[BOOT] WiFi connected! IP: 192.168.1.42
[BOOT] RSSI: -45 dBm
[BOOT] Setup complete. Entering main loop.

[DATA] temp: 25.3 C | humidity: 62.1 % | ac: OFF
[DATA] temp: 25.4 C | humidity: 62.0 % | ac: OFF
[DATA] POST -> http://192.168.1.100:3000/api/climate
[DATA] HTTP response code: 200
[EVENT] Threshold triggered — AC turned ON
[EVENT] Reason: temp=27.2C, hum=65.3%
[EVENT] IR signal sent: AC ON
```

## Changing the AC Protocol

The firmware defaults to the **Coolix** protocol, which works with most Chinese AC brands (Midea, Gree, Haier, AUX, and many others).

If your AC does not respond to Coolix commands, you need to change the protocol. The `IRremoteESP8266` library supports dozens of AC brands.

### Common protocol changes:

**For Samsung AC:**
Replace in main.ino:
```cpp
// Change this:
#include <ir_Coolix.h>
IRCoolixAC ac(PIN_IR_TX);

// To this:
#include <ir_Samsung.h>
IRSamsungAc ac(PIN_IR_TX);
```

**For Gree AC:**
```cpp
#include <ir_Gree.h>
IRGreeAC ac(PIN_IR_TX);
```

**For Daikin AC:**
```cpp
#include <ir_Daikin.h>
IRDaikinESP ac(PIN_IR_TX);
```

**For Mitsubishi AC:**
```cpp
#include <ir_Mitsubishi.h>
IRMitsubishiAC ac(PIN_IR_TX);
```

Note: Different AC classes may have slightly different method names for setTemp(), setFan(), setMode(), etc. Check the IRremoteESP8266 library examples for your specific protocol.

### Finding your AC protocol

If you don't know your AC's protocol:
1. Add an IR receiver (VS1838B, ~$0.20) to the circuit
2. Use the IRremoteESP8266 library's `IRrecvDumpV2` example sketch
3. Point your AC remote at the receiver and press a button
4. The Serial Monitor will show the detected protocol name

## HTTP API Format

### Outbound POST (sent by this device)

```json
{
  "temperature": 25.3,
  "humidity": 62.1,
  "ac_state": false,
  "ac_mode": "off",
  "uptime_seconds": 3600,
  "wifi_rssi": -45
}
```

### Expected Response (from your server)

```json
{
  "ac_command": "on",
  "temp_threshold": 26.0,
  "humidity_threshold": 70.0
}
```

**ac_command values:**
- `"on"` — turn AC on
- `"off"` — turn AC off
- `"auto"` — resume local threshold control
- `"none"` — no action (or omit the field)

Note: `temp_threshold` and `humidity_threshold` in the response are logged but not automatically applied in this firmware version. Edit the firmware to enable dynamic threshold updates if needed.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| "avrdude: ser_open(): can't open device" | Install CP2102 or CH340 USB driver |
| Port not found in Arduino IDE | Try a different USB cable (must be data cable, not charge-only) |
| "Connecting..." hangs during upload | Hold BOOT button on ESP32 during upload |
| Board not in board list | Install ESP32 board support (see above) |
| "AHT20 sensor NOT found" | Check I2C wiring: SDA=GPIO21, SCL=GPIO22. Check 3.3V power. |
| WiFi won't connect | Verify SSID and password. ESP32 supports 2.4GHz only (not 5GHz). |
| HTTP POST fails | Check endpoint URL. Verify server is reachable from ESP32's network. |
| AC does not respond to IR | Check IR LED polarity. Try a different protocol. Aim LEDs at AC receiver. |
| Temperature reads 2-3 degrees high | Move AHT20 sensor away from ESP32 with longer wires |
| ESP32 brownout resets | Use a higher-quality USB cable and 5V/1A+ adapter |

## GPIO15 Boot Note

GPIO15 is used for the AC state LED. This is an ESP32 strapping pin that must be LOW at boot for normal UART debug output. The LED circuit naturally pulls this pin LOW (through the LED and resistor to ground), so boot behavior is correct. Do not add external pull-up resistors to GPIO15.
