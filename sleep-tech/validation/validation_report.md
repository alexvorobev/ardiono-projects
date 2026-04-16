# Validation Report

**Date**: 2026-04-16  
**Design Version**: 1.0 — Bedroom Climate Controller  
**Verdict**: PASS WITH WARNINGS

---

## Summary

The design is electrically sound with no critical safety issues. All voltage rails are correct, GPIO current limits are respected, and the power budget is well within USB 5V/1A capability. The transistor-driven IR LED circuit is properly designed. Two warnings are noted regarding IR resistor power dissipation margin and GPIO15 boot strapping behavior, but neither prevents a safe build.

---

## Critical Issues (FAIL if any present)

None.

---

## Warnings (PASS but must review)

### WARN-001: IR Current-Limiting Resistor R2 Near Power Rating
- **Location**: R2 (33 Ohm, 1/4W)
- **Problem**: Calculated current through R2 is ~79mA, giving power dissipation of I^2 * R = 0.079^2 * 33 = 0.206W. The 1/4W (0.25W) rating leaves only 18% headroom. In continuous operation this would be a concern.
- **Recommendation**: This is acceptable because IR signals are pulsed (mark/space modulated at 38kHz with <1ms total burst duration, and commands sent only occasionally). Average power dissipation is negligible. However, if the user modifies firmware to send continuous IR, the resistor could overheat. For extra safety margin, a 1/2W resistor could be used instead (same cost). Note this in the assembly manual.

### WARN-002: GPIO15 Is a Boot Strapping Pin
- **Location**: GPIO15 (connected to blue LED D3 via R4)
- **Problem**: GPIO15 is an ESP32 strapping pin. It must be LOW at boot for the UART0 debug output to function correctly. If pulled HIGH during boot, the ESP32 will output debug data on MTDO instead of UART0.
- **Recommendation**: The current design is SAFE because the LED circuit pulls GPIO15 LOW by default (LED cathode to GND, no pull-up). The GPIO only goes HIGH when firmware drives it. This is the correct behavior. No action needed, but document this in the firmware README so users don't add external pull-ups to this pin.

### WARN-003: GPIO2 Behavior During Boot
- **Location**: GPIO2 (connected to green LED D2 via R3)
- **Problem**: GPIO2 is also a strapping pin. It must be LOW or floating at boot for the ESP32 to boot from internal flash. The external green LED connected via R3 to GND pulls GPIO2 LOW through the LED's forward path, which is correct for normal boot. However, the onboard LED on many ESP32 DevKits is also on GPIO2, which means both LEDs will illuminate together.
- **Recommendation**: No action required for boot safety. The dual-LED behavior on GPIO2 (onboard + external) is noted in the design and is a feature, not a bug. Document in the manual that the onboard blue LED (on some boards) will mirror the green external WiFi LED.

---

## Suggestions (Optional improvements)

- **S1**: Consider using a 47 Ohm resistor for R2 instead of 33 Ohm. This would reduce IR LED current to ~55mA (still good range) while dropping R2 power dissipation to 0.14W (well within 1/4W). Trade-off is slightly reduced IR range.
- **S2**: Adding an IR receiver module (VS1838B, ~$0.20) would allow the device to learn the user's specific AC remote codes, greatly improving compatibility. Could be added as a future upgrade without design changes (uses one additional GPIO pin).
- **S3**: For long-term deployment, consider moving AHT20 to a short cable (10-15cm dupont wires) to thermally isolate it from ESP32 heat. The design notes mention this but it could be made a formal requirement.

---

## Approved Components

| Ref | Component | Status |
|-----|-----------|--------|
| U1 | ESP32-WROOM-32 Clone DevKit | APPROVED — correct MCU choice for WiFi requirement |
| U2 | AHT20 Temperature/Humidity Sensor | APPROVED — superior to DHT22, correct voltage (3.3V) |
| D1 | IR LED 940nm x2 | APPROVED — correct wavelength, properly driven via transistor |
| Q1 | S8050 NPN Transistor | APPROVED — adequate for IR LED current, proper base resistor |
| R1 | 1K Ohm Resistor | APPROVED — correct base drive calculation |
| R2 | 33 Ohm Resistor | APPROVED WITH NOTE — see WARN-001 |
| D2 | Green LED 3mm | APPROVED — correct current limiting |
| D3 | Blue LED 3mm | APPROVED — correct current limiting |
| R3 | 120 Ohm Resistor | APPROVED — (3.3V - 2.0V) / 120 = 10.8mA, safe |
| R4 | 33 Ohm Resistor | APPROVED — (3.3V - 3.0V) / 33 = 9mA, safe |
| C1 | 100nF Ceramic Capacitor x2 | APPROVED — proper decoupling |
| C2 | 10uF Electrolytic Capacitor | APPROVED — bulk decoupling for IR circuit |
| BB1 | Breadboard 400pt | APPROVED |
| W1 | Dupont Jumper Wires | APPROVED |
| USB1 | Micro-USB Data Cable | APPROVED |
| PS1 | USB 5V/1A Adapter | APPROVED — sufficient capacity |

---

## Validation Checklist

- [x] Voltage rails verified — 3.3V and 5V rails correctly assigned to all components
- [x] GPIO current limits checked — all pins within ESP32 12mA recommended maximum
- [x] Power supply capacity verified — 442mA peak (with margin) vs 1000mA available
- [x] No pin conflicts detected — no UART, SPI, or I2C conflicts
- [x] No I2C address collisions — single device at 0x38
- [x] Boot strapping pins reviewed — GPIO2 and GPIO15 safe with current circuit (see WARN-002, WARN-003)
- [x] Decoupling capacitors specified — 100nF near AHT20, 10uF on 5V rail
- [x] I2C pull-ups addressed — AHT20 module includes onboard pull-ups
- [x] No logic level conflicts — 3.3V GPIO drives transistor base (compatible), AHT20 on 3.3V I2C (native)
- [x] No inductive loads without flyback protection (N/A — no inductive loads)
- [x] No battery protection issues (N/A — USB powered only)
- [x] No mains voltage hazards (N/A — IR control only, no mains switching)
- [x] BOM cost verified — ~$7 total, all components available on AliExpress
- [x] Chinese analog components preferred — AHT20 over DHT22, ESP32 clone, S8050 transistor
