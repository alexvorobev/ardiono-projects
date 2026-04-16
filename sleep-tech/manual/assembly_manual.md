# Bedroom Climate Controller -- Assembly Manual

**Version 1.0**  
**Estimated assembly time: 30 minutes**  
**Difficulty: Beginner**

---

## Safety First

**Electricity Warning**  
Never connect power (USB cable) while adding or moving wires. Always disconnect USB first.

**Heat Warning**  
No soldering is required for this project. All connections use a breadboard and jumper wires.

**Component Warning**  
Electronic components can be damaged by static electricity. Touch a metal object (doorknob, desk frame) before handling components to discharge static.

---

## Tools Required

- Half-size breadboard, 400 points (included in BOM as BB1)
- Jumper wires, male-to-male (included in BOM as W1)
- Micro-USB data cable (included in BOM as USB1)
- USB 5V/1A wall adapter (included in BOM as PS1)
- Computer with Arduino IDE installed (for programming)
- Optional: multimeter (for troubleshooting)

No soldering iron needed. No additional tools required.

---

## Parts Checklist

Before starting, find all parts and place them on your workspace. Check off each one.

| Done | Ref | Component | Qty | What It Looks Like |
|------|-----|-----------|-----|--------------------|
| [ ] | U1 | ESP32-WROOM-32 DevKit (30-pin) | 1 | Blue or black board, ~51x28mm, with metal WiFi module and micro-USB port |
| [ ] | U2 | AHT20 Sensor Module | 1 | Small purple or blue PCB, 4 pins labeled VCC/GND/SDA/SCL |
| [ ] | D1a | IR LED 940nm (5mm) | 1 | Clear/slightly purple tinted LED, 5mm diameter, two legs |
| [ ] | D1b | IR LED 940nm (5mm) | 1 | Same as D1a — you need two of these |
| [ ] | Q1 | S8050 NPN Transistor | 1 | Small black component with 3 legs and a flat side, marked "S8050" or "J3Y" |
| [ ] | R1 | Resistor 1K Ohm | 1 | Small cylinder with colored bands: brown-black-red-gold |
| [ ] | R2 | Resistor 33 Ohm | 1 | Small cylinder with colored bands: orange-orange-black-gold |
| [ ] | R3 | Resistor 120 Ohm | 1 | Small cylinder with colored bands: brown-red-brown-gold |
| [ ] | R4 | Resistor 33 Ohm | 1 | Small cylinder with colored bands: orange-orange-black-gold (same as R2) |
| [ ] | D2 | Green LED 3mm | 1 | Small green or clear-green lens, two legs (one longer than the other) |
| [ ] | D3 | Blue LED 3mm | 1 | Small blue or clear-blue lens, two legs (one longer than the other) |
| [ ] | C1a | Ceramic Capacitor 100nF | 1 | Tiny yellow/brown disc or rectangle marked "104" |
| [ ] | C1b | Ceramic Capacitor 100nF | 1 | Same as C1a — you need two of these |
| [ ] | C2 | Electrolytic Capacitor 10uF | 1 | Small cylinder with a stripe on one side (stripe = negative leg) |
| [ ] | BB1 | Breadboard 400 points | 1 | White or transparent plastic board with many holes |
| [ ] | W1 | Jumper Wire Kit (M-M) | 1 | Bundle of colored wires with pin ends |
| [ ] | USB1 | Micro-USB Data Cable | 1 | Must be a DATA cable (not charge-only) |
| [ ] | PS1 | USB 5V/1A Wall Adapter | 1 | Any standard phone charger with USB port |

**Note on Chinese components:** Your components may look slightly different from the descriptions. This is normal. Check the markings and pin count, not the color.

**How to identify resistor values by color bands:**
- 1K Ohm (R1): Brown-Black-Red-Gold
- 33 Ohm (R2, R4): Orange-Orange-Black-Gold
- 120 Ohm (R3): Brown-Red-Brown-Gold

If in doubt, use a multimeter set to resistance (Ohm) mode to verify.

---

## Orientation Reference

Orient your breadboard like this for all steps. The power rails (marked + and -) run along the long edges.

```
         Column numbers (approximate)
         1    5    10   15   20   25   30
    +  [ + + + + + + + + + + + + + + + ]  ← Red line = Positive rail
    -  [ - - - - - - - - - - - - - - - ]  ← Blue/black line = Ground rail

  a    [ .  .  .  .  .  .  .  .  .  .  ]
  b    [ .  .  .  .  .  .  .  .  .  .  ]
  c    [ .  .  .  .  .  .  .  .  .  .  ]
  d    [ .  .  .  .  .  .  .  .  .  .  ]
  e    [ .  .  .  .  .  .  .  .  .  .  ]
       ================================== ← Center gap
  f    [ .  .  .  .  .  .  .  .  .  .  ]
  g    [ .  .  .  .  .  .  .  .  .  .  ]
  h    [ .  .  .  .  .  .  .  .  .  .  ]
  i    [ .  .  .  .  .  .  .  .  .  .  ]
  j    [ .  .  .  .  .  .  .  .  .  .  ]

    +  [ + + + + + + + + + + + + + + + ]  ← Red line = Positive rail
    -  [ - - - - - - - - - - - - - - - ]  ← Blue/black line = Ground rail
```

**Key rules:**
- Holes in the same row (a-e or f-j) and same column number are electrically connected.
- The center gap separates the top half (rows a-e) from the bottom half (rows f-j).
- The + and - rails run the full length of the board and are independent from the main grid.

---

## Phase 1: Place the ESP32

### Step 1: Insert the ESP32 DevKit into the breadboard

Place the ESP32 DevKit so it straddles the center gap of the breadboard. The USB port should face the LEFT side of the board.

**What to do:**
Insert U1 (ESP32 DevKit) with its left row of pins in column e (rows 1-15) and its right row of pins in column f (rows 1-15). Push down firmly until the pins are fully seated.

```
         1    5    10   15
  e    [ E32  E32  E32  E32 ]  ← ESP32 left pins
       ==========================
  f    [ E32  E32  E32  E32 ]  ← ESP32 right pins

  USB port is at row 1 (left side)
```

**Check:** The ESP32 sits flat on the breadboard. All pins are inserted into holes. No pins are bent or missing holes. The board straddles the center gap with pins on both sides.

---

## Phase 2: Power Wiring

### Step 2: Connect the ground rail

Connect the ESP32 GND pin to the breadboard ground rail (- rail).

**What to do:**
Using a BLACK jumper wire, connect from the ESP32 GND pin (row 2, column f side) to the bottom ground rail (-).

**Wire color:** BLACK (always use black for ground connections)

**Check:** Black wire runs from ESP32 GND to the - rail.

### Step 3: Connect the 5V rail

Connect the ESP32 5V (VIN) pin to the breadboard positive rail (+ rail).

**What to do:**
Using a RED jumper wire, connect from the ESP32 VIN/5V pin (row 1, column f side — check your board's silkscreen label for "VIN" or "5V") to the bottom positive rail (+).

**Wire color:** RED (always use red for positive power)

**Check:** Red wire runs from ESP32 5V to the + rail.

### Step 4: Connect the 3.3V rail

Connect the ESP32 3.3V pin to the top positive rail for sensor power.

**What to do:**
Using a RED jumper wire, connect from the ESP32 3.3V pin (row 1, column e side — check silkscreen for "3V3" or "3.3V") to the top positive rail (+).

**Wire color:** RED

**Check:** Red wire runs from ESP32 3.3V to the top + rail.

### Step 5: Connect ground rails together

Connect both ground rails so all components share a common ground.

**What to do:**
Using a BLACK jumper wire, connect the top ground rail (-) to the bottom ground rail (-) at any convenient column.

**Wire color:** BLACK

**Check:** Both - rails are now connected. You should have: bottom + = 5V, top + = 3.3V, both - rails = GND.

---

## Checkpoint 1: Power Rails

Your board should now have:
- ESP32 seated across the center gap (rows 1-15)
- Bottom + rail = 5V (red wire from ESP32 VIN)
- Top + rail = 3.3V (red wire from ESP32 3.3V)
- Both - rails = GND (connected together with black wire)

**Do NOT connect USB yet.** Continue to the next phase.

---

## Phase 3: AHT20 Temperature/Humidity Sensor

### Step 6: Place the AHT20 sensor module

Insert the AHT20 module into the breadboard, away from the ESP32 to avoid heat interference.

**What to do:**
Insert U2 (AHT20 module) into rows a-d at columns 20-23 (or wherever the 4 pins fit). The module's pin labels should be readable.

> Important: Position the AHT20 as far from the ESP32 as possible on the breadboard. The ESP32 generates heat that can affect temperature readings. If your breadboard allows, use 10-15cm jumper wires to place the sensor off the breadboard entirely.

**Check:** AHT20 is inserted with all 4 pins in the breadboard. Pins are not bent.

### Step 7: Power the AHT20 — VCC

Connect the AHT20 VCC pin to 3.3V.

**What to do:**
Using a RED jumper wire, connect from the AHT20 VCC pin to the top + rail (3.3V).

**Wire color:** RED

**Check:** Red wire from AHT20 VCC to top + rail.

### Step 8: Ground the AHT20

Connect the AHT20 GND pin to ground.

**What to do:**
Using a BLACK jumper wire, connect from the AHT20 GND pin to the nearest - rail (ground).

**Wire color:** BLACK

**Check:** Black wire from AHT20 GND to - rail.

### Step 9: Connect AHT20 SDA (data line)

Connect the AHT20 SDA pin to ESP32 GPIO21.

**What to do:**
Using a YELLOW jumper wire, connect from the AHT20 SDA pin to ESP32 GPIO21 (check your board's silkscreen — look for "21" or "GPIO21", typically row 11 on the left side of 30-pin boards).

**Wire color:** YELLOW (SDA = data)

**Check:** Yellow wire from AHT20 SDA to ESP32 GPIO21.

### Step 10: Connect AHT20 SCL (clock line)

Connect the AHT20 SCL pin to ESP32 GPIO22.

**What to do:**
Using a GREEN jumper wire, connect from the AHT20 SCL pin to ESP32 GPIO22 (check silkscreen — look for "22" or "GPIO22", typically row 14 on the left side).

**Wire color:** GREEN (SCL = clock)

**Check:** Green wire from AHT20 SCL to ESP32 GPIO22.

### Step 11: Add decoupling capacitor near AHT20

Place a 100nF ceramic capacitor across the AHT20 power pins.

**What to do:**
Insert C1a (100nF ceramic capacitor, marked "104") with one leg in the same row as AHT20 VCC and the other leg in the same row as AHT20 GND. The capacitor has no polarity — either direction works.

**Check:** Capacitor C1a bridges between the VCC and GND rows of the AHT20.

---

## Checkpoint 2: Sensor Connected

Your board should now have:
- ESP32 on the breadboard
- AHT20 sensor connected with 4 wires (red=VCC, black=GND, yellow=SDA, green=SCL)
- 100nF capacitor near AHT20

**Quick test (optional):**
1. Connect USB cable to ESP32 and computer
2. The ESP32 power LED should light up
3. No components should get hot — touch the AHT20 gently after 5 seconds
4. Disconnect USB before continuing

---

## Phase 4: IR Transmitter Circuit

This is the most complex part. Follow each step carefully.

> Important: The S8050 transistor has a specific pinout. Hold it with the flat side facing you: left pin = Emitter (E), center pin = Base (B), right pin = Collector (C). If you use a 2N2222 instead, the pinout is different — check its datasheet.

```
    S8050 Pinout (flat side facing you):

      E   B   C
      |   |   |
    +-----------+
    |   S8050   |
    |  (flat)   |
    +-----------+
```

### Step 12: Place the S8050 transistor

Insert Q1 (S8050) into the breadboard.

**What to do:**
Insert Q1 into three adjacent holes in the lower section of the breadboard (rows f-j), around column 25. The flat side should face toward you (toward row j). Each leg goes into a different row.

**Check:** Transistor is inserted with 3 legs in 3 separate rows. Flat side faces you.

### Step 13: Connect transistor emitter to ground

Connect the Emitter pin (left pin, flat side facing you) of Q1 to the ground rail.

**What to do:**
Using a BLACK jumper wire, connect from the row containing Q1's Emitter pin to the nearest - rail (ground).

**Wire color:** BLACK

**Check:** Q1 Emitter connected to ground.

### Step 14: Place the base resistor R1

Connect R1 (1K Ohm) between GPIO4 and the transistor base.

**What to do:**
Insert R1 (1K Ohm — brown-black-red-gold bands) with one leg in an empty row and the other leg in the same row as Q1's Base pin (center pin). Then use an ORANGE jumper wire to connect R1's other leg to ESP32 GPIO4 (check silkscreen for "4" or "GPIO4", typically row 5 on the left side).

**Wire color:** ORANGE (for the jumper wire from GPIO4 to R1)

**Check:** R1 connects between GPIO4 and Q1's base pin, with an orange wire running to the ESP32.

### Step 15: Place the first IR LED (D1a)

Connect D1a with its cathode (short leg) toward the transistor collector.

**What to do:**
Insert D1a (IR LED) with its cathode (short leg / flat edge side) in the same row as Q1's Collector pin (right pin), and its anode (long leg) in an adjacent empty row above.

> Warning: IR LEDs look clear/slightly purple. They emit invisible light — you cannot see if they are working with your eyes. A phone camera can usually detect IR light as a faint purple/white glow.

**Check:** D1a cathode in same row as Q1 collector. Anode in the row above.

### Step 16: Place the second IR LED (D1b)

Connect D1b in series with D1a.

**What to do:**
Insert D1b (IR LED) with its cathode (short leg) in the same row as D1a's anode (long leg). D1b's anode (long leg) goes into the next empty row above.

**Check:** D1b cathode connects to D1a anode (same row). Two IR LEDs now form a chain.

### Step 17: Place the current-limiting resistor R2

Connect R2 (33 Ohm) between the IR LED chain and the 5V rail.

**What to do:**
Insert R2 (33 Ohm — orange-orange-black-gold bands) with one leg in the same row as D1b's anode (long leg) and the other leg connected to the bottom + rail (5V) via a short jumper wire.

> Note on R2 power rating: This resistor handles pulsed current during IR transmission. For extra safety, use a 1/2W resistor if available. A standard 1/4W resistor works fine for normal IR remote operation.

**Wire color:** RED (for the jumper from R2 to the 5V + rail)

**Check:** The complete IR circuit path should be: 5V → R2 → D1b anode → D1b cathode/D1a anode → D1a cathode/Q1 collector → Q1 emitter → GND.

### Step 18: Add bulk decoupling capacitor C2

Place C2 (10uF electrolytic) near the IR circuit on the 5V rail.

**What to do:**
Insert C2 (10uF electrolytic capacitor) with its positive leg (longer leg, no stripe) in the bottom + rail (5V) and its negative leg (shorter leg, stripe marking) in the bottom - rail (GND). Place it near the IR circuit area (around column 25-28).

> Warning: Electrolytic capacitors have polarity. The NEGATIVE side has a stripe printed on the body. The POSITIVE leg is longer. Reversing polarity can damage the capacitor.

**Check:** C2 positive leg in + rail (5V), negative leg in - rail (GND). Stripe on capacitor body faces the - rail side.

---

## Checkpoint 3: IR Circuit Complete

Your IR transmitter circuit should now be:

```
ESP32 GPIO4 --[orange wire]--> R1 (1K) --> Q1 Base
                                           Q1 Emitter --> GND (black wire)
                                           Q1 Collector --> D1a cathode
                                                           D1a anode --> D1b cathode
                                                                        D1b anode --> R2 (33 Ohm) --> 5V rail
```

All current flows from 5V through R2, through both IR LEDs, through Q1 to ground — controlled by the signal on GPIO4.

---

## Phase 5: Status LEDs

### Step 19: Place the green WiFi LED (D2) and resistor R3

**What to do:**
1. Insert R3 (120 Ohm — brown-red-brown-gold bands) with one leg in an empty row around column 28 and the other leg in the next row.
2. Insert D2 (green LED) with its anode (long leg) in the same row as one end of R3, and its cathode (short leg) in a row connected to the - rail (ground).
3. Use a WHITE jumper wire to connect R3's free leg to ESP32 GPIO2 (check silkscreen for "2" or "GPIO2", typically row 4 on the left side).
4. Use a BLACK jumper wire to connect D2's cathode row to the - rail (ground).

**Wire color:** WHITE (signal wire to GPIO2), BLACK (ground)

**Check:** GPIO2 → white wire → R3 → D2 anode → D2 cathode → GND. The green LED circuit is complete.

### Step 20: Place the blue AC state LED (D3) and resistor R4

**What to do:**
1. Insert R4 (33 Ohm — orange-orange-black-gold bands) with one leg in an empty row around column 29 and the other leg in the next row.
2. Insert D3 (blue LED) with its anode (long leg) in the same row as one end of R4, and its cathode (short leg) in a row connected to the - rail (ground).
3. Use a BLUE jumper wire to connect R4's free leg to ESP32 GPIO15 (check silkscreen for "15" or "GPIO15", typically row 3 on the left side).
4. Use a BLACK jumper wire to connect D3's cathode row to the - rail (ground).

**Wire color:** BLUE (signal wire to GPIO15), BLACK (ground)

**Check:** GPIO15 → blue wire → R4 → D3 anode → D3 cathode → GND. The blue LED circuit is complete.

---

## Checkpoint 4: All Components Placed

Your complete board should now have:
- ESP32 DevKit straddling the center gap
- AHT20 sensor module with 4 wires + decoupling cap
- IR transmitter circuit (transistor + 2 IR LEDs + 2 resistors + bulk cap)
- Green WiFi LED with resistor
- Blue AC state LED with resistor
- All ground rails connected
- 5V rail (bottom +) and 3.3V rail (top +) separated

**Wire color summary:**
- RED wires: power (5V or 3.3V)
- BLACK wires: ground
- YELLOW wire: I2C SDA (data)
- GREEN wire: I2C SCL (clock)
- ORANGE wire: IR signal (GPIO4)
- WHITE wire: WiFi LED (GPIO2)
- BLUE wire: AC LED (GPIO15)

---

## Power-On Test (Do this BEFORE uploading firmware)

### What to check (no software needed yet)

1. **Disconnect all power** (no USB cable connected)
2. **Double-check all wiring** against the connection table below
3. **Verify no loose wires** are touching each other
4. **Verify electrolytic capacitor C2 polarity** (stripe = negative = toward - rail)
5. **Connect USB cable** to ESP32 and your computer
6. **Observe for 5 seconds:**
   - The ESP32 power LED is ON (small red or blue LED on the DevKit board) --> good
   - No components are getting hot --> good
   - No burning smell --> good
   - If anything is hot or smells: **DISCONNECT IMMEDIATELY** and recheck wiring
7. **Disconnect USB** before proceeding to firmware upload

---

## Complete Connection Reference Table

| From | From Pin | To | To Pin | Wire Color |
|------|----------|----|--------|------------|
| ESP32 (U1) | GND | Breadboard | Bottom - rail | Black |
| ESP32 (U1) | VIN/5V | Breadboard | Bottom + rail | Red |
| ESP32 (U1) | 3.3V | Breadboard | Top + rail | Red |
| Breadboard | Top - rail | Breadboard | Bottom - rail | Black |
| ESP32 (U1) | GPIO21 | AHT20 (U2) | SDA | Yellow |
| ESP32 (U1) | GPIO22 | AHT20 (U2) | SCL | Green |
| AHT20 (U2) | VCC | Breadboard | Top + rail (3.3V) | Red |
| AHT20 (U2) | GND | Breadboard | - rail | Black |
| ESP32 (U1) | GPIO4 | R1 (1K) | Lead 1 | Orange |
| R1 (1K) | Lead 2 | Q1 (S8050) | Base (center) | On breadboard |
| Q1 (S8050) | Emitter (left) | Breadboard | - rail | Black |
| Q1 (S8050) | Collector (right) | D1a (IR LED) | Cathode (short) | On breadboard |
| D1a (IR LED) | Anode (long) | D1b (IR LED) | Cathode (short) | On breadboard |
| D1b (IR LED) | Anode (long) | R2 (33 Ohm) | Lead 1 | On breadboard |
| R2 (33 Ohm) | Lead 2 | Breadboard | Bottom + rail (5V) | Red |
| ESP32 (U1) | GPIO2 | R3 (120 Ohm) | Lead 1 | White |
| R3 (120 Ohm) | Lead 2 | D2 (Green LED) | Anode (long) | On breadboard |
| D2 (Green LED) | Cathode (short) | Breadboard | - rail | Black |
| ESP32 (U1) | GPIO15 | R4 (33 Ohm) | Lead 1 | Blue |
| R4 (33 Ohm) | Lead 2 | D3 (Blue LED) | Anode (long) | On breadboard |
| D3 (Blue LED) | Cathode (short) | Breadboard | - rail | Black |
| C1a (100nF) | Lead 1 | AHT20 (U2) | VCC row | On breadboard |
| C1a (100nF) | Lead 2 | AHT20 (U2) | GND row | On breadboard |
| C2 (10uF) | + (long leg) | Breadboard | Bottom + rail (5V) | On breadboard |
| C2 (10uF) | - (short/stripe) | Breadboard | Bottom - rail | On breadboard |

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| ESP32 not recognized by computer | Missing USB-UART driver | Install CP2102 or CH340 driver (check which chip your board uses) |
| ESP32 power LED does not light up | Charge-only USB cable | Replace with a data-capable USB cable |
| AHT20 sensor reads wrong values | SDA/SCL wires swapped | Swap the yellow and green wires |
| AHT20 not detected at all | Wrong I2C pins or no power | Verify GPIO21=SDA, GPIO22=SCL. Check 3.3V power to sensor. |
| Temperature reads too high | Sensor too close to ESP32 | Move AHT20 away from ESP32 using longer jumper wires (10-15cm) |
| IR does not control the AC | Wrong IR protocol in firmware | Change the AC_PROTOCOL setting in firmware (see Software README) |
| IR does not control the AC | IR LEDs not aimed at AC unit | Point the IR LEDs directly at the AC unit's IR receiver (usually on the front panel) |
| IR does not control the AC | IR LEDs inserted backward | Check polarity: long leg = anode, short leg = cathode |
| Green LED always on/off | GPIO2 wiring issue | Verify white wire connects GPIO2 to R3. Check LED polarity. |
| Blue LED always on | GPIO15 pulled HIGH at boot | This is normal briefly during boot. It should be controllable after firmware starts. |
| ESP32 keeps rebooting | Short circuit or power issue | Disconnect USB. Check for bare wires touching. Verify no components are plugged in backward. |
| WiFi won't connect | Wrong SSID/password in firmware | Double-check WIFI_SSID and WIFI_PASSWORD in main.ino |
| "Upload failed" in Arduino IDE | Wrong board selected or boot mode | Hold BOOT button on ESP32 while uploading. Select "ESP32 Dev Module" in Tools > Board. |

---

## Next Steps

After assembly is complete and the power-on test passes:

1. Upload the firmware following the instructions in `firmware/README_software.md`
2. Open the Serial Monitor at 115200 baud to verify sensor readings
3. Configure your WiFi credentials and HTTP endpoint in the firmware
4. Point the IR LEDs at your air conditioner
5. Test the IR control by monitoring the Serial output

Your Bedroom Climate Controller is now assembled.
