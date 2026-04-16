# Wiring Diagram - Bedroom Climate Controller

## System Overview

```mermaid
graph TD
    subgraph Power["Power Supply"]
        USB["USB 5V/1A Adapter<br/>(PS1)"]
        CABLE["Micro-USB Cable<br/>(USB1)"]
    end

    subgraph MCU["ESP32-WROOM-32 DevKit (U1)"]
        V5["5V Pin"]
        V33["3.3V Pin"]
        GND_MCU["GND"]
        SDA["GPIO21 (SDA)"]
        SCL["GPIO22 (SCL)"]
        IR_PIN["GPIO4 (IR TX)"]
        WIFI_LED_PIN["GPIO2 (WiFi LED)"]
        AC_LED_PIN["GPIO15 (AC LED)"]
    end

    subgraph Sensor["Temperature/Humidity Sensor"]
        AHT20_VCC["U2: AHT20 VCC"]
        AHT20_GND["U2: AHT20 GND"]
        AHT20_SDA["U2: AHT20 SDA"]
        AHT20_SCL["U2: AHT20 SCL"]
    end

    subgraph IR_Circuit["IR Transmitter Circuit"]
        R1["R1: 1K Ohm"]
        Q1_B["Q1: S8050 Base"]
        Q1_C["Q1: S8050 Collector"]
        Q1_E["Q1: S8050 Emitter"]
        D1A["D1a: IR LED 940nm"]
        D1B["D1b: IR LED 940nm"]
        R2["R2: 33 Ohm"]
    end

    subgraph Status_LEDs["Status LEDs"]
        R3["R3: 120 Ohm"]
        D2["D2: Green LED<br/>(WiFi Status)"]
        R4["R4: 33 Ohm"]
        D3["D3: Blue LED<br/>(AC State)"]
    end

    USB -->|"5V USB"| CABLE -->|"Micro-USB"| MCU

    %% Sensor connections (3.3V)
    V33 -->|"3.3V Red"| AHT20_VCC
    GND_MCU -->|"GND Black"| AHT20_GND
    SDA -->|"SDA Yellow"| AHT20_SDA
    SCL -->|"SCL Green"| AHT20_SCL

    %% IR circuit (5V powered, 3.3V signal)
    IR_PIN -->|"3.3V signal"| R1 --> Q1_B
    Q1_E -->|"GND"| GND_MCU
    Q1_C --> D1A --> D1B --> R2 --> V5

    %% WiFi LED
    WIFI_LED_PIN -->|"3.3V signal"| R3 --> D2 -->|"Cathode"| GND_MCU

    %% AC LED  
    AC_LED_PIN -->|"3.3V signal"| R4 --> D3 -->|"Cathode"| GND_MCU
```

## Detailed Connection Table

| From | From Pin | To | To Pin | Wire Color | Signal/Notes |
|------|----------|----|--------|------------|-------------|
| ESP32 (U1) | 3.3V | AHT20 (U2) | VCC | Red | 3.3V power |
| ESP32 (U1) | GND | AHT20 (U2) | GND | Black | Ground |
| ESP32 (U1) | GPIO21 | AHT20 (U2) | SDA | Yellow | I2C Data |
| ESP32 (U1) | GPIO22 | AHT20 (U2) | SCL | Green | I2C Clock |
| ESP32 (U1) | GPIO4 | R1 (1K) | Lead 1 | Orange | IR control signal |
| R1 (1K) | Lead 2 | Q1 (S8050) | Base | -- | Via resistor |
| Q1 (S8050) | Emitter | Breadboard | GND rail | Black | Ground |
| Q1 (S8050) | Collector | D1a (IR LED) | Cathode | -- | Current sink |
| D1a (IR LED) | Anode | D1b (IR LED) | Cathode | -- | Series LEDs |
| D1b (IR LED) | Anode | R2 (33 Ohm) | Lead 1 | -- | Current limit |
| R2 (33 Ohm) | Lead 2 | ESP32 (U1) | 5V | Red | 5V supply for IR LEDs |
| ESP32 (U1) | GPIO2 | R3 (120 Ohm) | Lead 1 | White | WiFi status signal |
| R3 (120 Ohm) | Lead 2 | D2 (Green LED) | Anode | -- | Via resistor |
| D2 (Green LED) | Cathode | Breadboard | GND rail | Black | Ground |
| ESP32 (U1) | GPIO15 | R4 (33 Ohm) | Lead 1 | Blue | AC state signal |
| R4 (33 Ohm) | Lead 2 | D3 (Blue LED) | Anode | -- | Via resistor |
| D3 (Blue LED) | Cathode | Breadboard | GND rail | Black | Ground |
| ESP32 (U1) | GND | Breadboard | GND rail | Black | Common ground |
| C1 (100nF) | Lead 1 | AHT20 (U2) | VCC | -- | Decoupling (close to U2) |
| C1 (100nF) | Lead 2 | AHT20 (U2) | GND | -- | Decoupling |
| C2 (10uF) | + | ESP32 (U1) | 5V | -- | Bulk decoupling near IR circuit |
| C2 (10uF) | - | Breadboard | GND rail | -- | Ground |

## Breadboard Layout (Top View)

```
    ESP32 DevKit straddles the center channel of the breadboard.
    USB port faces LEFT.

    LEFT SIDE                    CENTER                    RIGHT SIDE
    (top rail +/-)                                        (bottom rail +/-)
    
    +5V  ========================[+]========================  +5V
    GND  ========================[-]========================  GND
    
    Row 1-15: ESP32 DevKit (left pins: rows 1-15, right pins: rows 1-15)
    
    Row 17-20: AHT20 sensor module (4 pins: VCC, GND, SDA, SCL)
    
    Row 22-26: IR transmitter circuit
        Row 22: R2 (33 Ohm) from +5V rail to row 23
        Row 23: D1b IR LED (anode from R2, cathode to row 24)
        Row 24: D1a IR LED (anode from D1b, cathode to row 25)
        Row 25: Q1 S8050 transistor (Collector=row24, Base=row26, Emitter=GND)
        Row 26: R1 (1K) from GPIO4 wire to Q1 base
    
    Row 28: Green LED + R3 (WiFi status)
    Row 29: Blue LED + R4 (AC state)
    
    Decoupling caps placed as close to their ICs as possible.
```

## S8050 NPN Transistor Pinout (TO-92, flat side facing you)

```
    Flat side facing you:
    
    E   B   C
    |   |   |
    =========
    | S8050 |
    |       |
    =========
    
    E = Emitter (left)  → GND
    B = Base (center)    → R1 → GPIO4
    C = Collector (right)→ IR LED cathode
```

## AHT20 Module Pinout (typical 4-pin module)

```
    ___________
    |  AHT20  |
    |         |
    | V G S C |
    | C N D L |
    | C D A   |
    |_________|
    
    VCC → 3.3V
    GND → GND
    SDA → GPIO21
    SCL → GPIO22
```

## LED Polarity Reference

```
    LED (3mm/5mm):
    
    Long leg (+) = Anode  → connects to resistor
    Short leg (-) = Cathode → connects to GND
    
    Flat edge on lens = Cathode side
```
