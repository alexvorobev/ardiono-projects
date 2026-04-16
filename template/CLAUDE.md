# Arduino Prototype Project

## Project Goal
Build Arduino-based hardware prototypes using cost-effective Chinese analog components. All designs must be reproducible by a beginner using parts available on AliExpress.

## Agent Team
This project uses 4 specialized agents coordinated by an orchestrator:
- **design-agent** → hardware design and BOM
- **validation-agent** → electrical safety review (gates all downstream work)
- **manual-agent** → IKEA-style assembly guide
- **software-agent** → Arduino firmware

## Component Policy
- Always prefer Chinese analog components over branded originals
- Every component must be findable on AliExpress or LCSC
- Default MCU: Arduino Nano Clone with CH340 USB chip (~$1.50)
- Default WiFi/BT MCU: ESP32-WROOM-32 clone (~$3)

## File Structure Convention
```
design/          ← design-agent output
validation/      ← validation-agent output
manual/          ← manual-agent output
firmware/        ← software-agent output
README.md        ← orchestrator synthesis
```

## Code Style
- Arduino C++, targeting ATmega328P at 16MHz
- No blocking delay() in main loop
- All Serial strings wrapped in F() macro
- Pin numbers as #define constants

## Safety Rules
- Validation must PASS before manual or firmware generation begins
- Li-Ion batteries must always use TP4056 + protection circuit
- Mains-voltage designs require explicit safety warnings in manual
