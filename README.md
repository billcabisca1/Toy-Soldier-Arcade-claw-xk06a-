# Toy-Soldier-Arcade-claw-xk06a-
Reverse engineering and upgrading board on Toy Soldier Claw machine
# Arcade Control Board Research

## Overview
This repository documents my research and reverse-engineering of an arcade-style control board (often used in claw machines or similar cabinets).

The goal is to understand:
- Power inputs
- Connector pinouts
- Control signals
- Display, sound, and actuator behavior

This is a learning project and a work in progress.

---

## Hardware
- Board model: (XK-6 / XK-6A / unknown)
- Source: Salvaged from arcade machine
- Voltage rails observed:
  - 5V
  - 12V
  - 24V / 48V (suspected)
2 pin on board shows 51vdc
lights running 24vdc powered from board
adjustment for voltage control on claw grip strength power is pwm coming from 2 pin adapter it is suspected that voltage is pulled off wire in harness and ground
suspected that home or limit is on 4 pin connector
---

## Connectors & Wiring

### Main Harness
| Pin | Color | Function | Notes |
|----|------|----------|-------|
| 1  | Red  | +5V      | Logic power |
| 2  | Black | GND     | Ground |
| 3  | Yellow | Motor | Claw movement |
| …  |       |          |       |

(Still being mapped)

---

## Observations
- Board controls joystick, claw motor, lights, and sound
- Some pins appear to be opto-isolated
- 48V line may drive claw coil or motor
- Display board connects via ribbon cable

---

## What I’ve Tested
- [ ] Power input confirmed
- [ ] Button inputs traced
- [ ] Motor outputs identified
- [ ] Display signals analyzed

---

## Open Questions
- What protocol does the display use?
- Is the claw strength PWM controlled?
- Can this board be reused with Arduino?

---

## Next Steps
- Draw full pinout diagram
- Test voltage under load
- Trace audio circuit
- Identify MCU

---

## Notes
This repo is a living document. Information will be updated as testing continues.
