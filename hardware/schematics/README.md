
# Hardware Schematics

This directory contains the hardware schematics and PCB design layout developed as part of the Wearable Proximity Awareness Hat (WPAH) senior design project at Jackson State University.

## 1. System Circuit Schematic

The system schematic illustrates the electrical connections and hardware configuration of the ESP32 microcontrollers, VL53L1X Time-of-Flight sensors, TCA9548A I2C multiplexer, ULN2003 motor driver, and coin vibration motors.

The design consists of two integrated assistive technology subsystems:

- **Wearable Hat:** Three ToF sensors monitor obstacles from the front, left, and right directions. An ESP32 processes sensor measurements and controls the vibration feedback.
- **Walking Stick:** A separate ESP32, ToF sensor, and vibration motor provide complementary ground-level obstacle detection.

## 2. PCB Design Layout

The PCB layout illustrates component placement and electrical routing for the wearable proximity awareness system.

The design shows the connections between the ESP32, three VL53L1X sensors, and associated hardware interfaces, documenting the electrical layout and component integration of the system.

## Design Notes

The schematics and PCB layout document the team's hardware architecture and electrical design developed throughout the senior design project.

These drawings represent the collaborative engineering design work and provide visual documentation of the system's hardware configuration. The single-sensor prototype implementation is documented separately in the repository's source code.

<img width="766" height="537" alt="System Circuit Schematic" src="https://github.com/user-attachments/assets/03cb446a-c69c-44d5-8a70-c2dc87b06e00" />

<img width="780" height="436" alt="PCB Design Layout" src="https://github.com/user-attachments/assets/7865b078-b858-4516-9a4f-71c3a6d64301" />

