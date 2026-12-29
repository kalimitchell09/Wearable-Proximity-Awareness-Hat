
# Hardware Schematics

This directory contains the hardware schematics and PCB design layout developed as part of the Wearable Proximity Awareness Hat (WPAH) senior design project at Jackson State University.

## 1. System Circuit Schematic

The system schematic illustrates the electrical connections between the ESP32 microcontrollers, VL53L1X Time-of-Flight sensors, TCA9548A I2C multiplexer, ULN2003 motor driver, and coin vibration motors.

The design includes two subsystems:

- **Wearable Hat:** Three ToF sensors monitor obstacles from the front, left, and right directions. An ESP32 processes sensor measurements and controls the vibration motors.
- **Walking Stick:** A separate ESP32, ToF sensor, and vibration motor provide complementary ground-level obstacle detection.

## 2. PCB Design Layout

The PCB layout illustrates the component placement and electrical routing for the wearable proximity awareness system.

The design shows the connections between the ESP32, three VL53L1X sensors, and associated hardware interfaces.

## Design Notes

The schematics document the team's proposed hardware architecture and electrical design.

These drawings represent the collaborative senior design work and should be distinguished from the single-sensor prototype documented in the source code.

<img width="766" height="537" alt="image" src="https://github.com/user-attachments/assets/03cb446a-c69c-44d5-8a70-c2dc87b06e00" />

<img width="780" height="436" alt="image" src="https://github.com/user-attachments/assets/7865b078-b858-4516-9a4f-71c3a6d64301" />

