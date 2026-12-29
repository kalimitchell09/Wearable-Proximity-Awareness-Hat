
# Wearable Proximity Awareness Hat (WPAH)

## Project Overview

The Wearable Proximity Awareness Hat (WPAH) is an assistive technology system designed to improve spatial awareness and obstacle detection for individuals with visual impairments.

The system uses Time-of-Flight (ToF) distance sensors to detect nearby objects and communicates obstacle proximity through vibration-based haptic feedback. The design focuses on detecting obstacles at head and upper-body level, complementing traditional mobility aids.

This project was developed as part of a collaborative Senior Design engineering project at Jackson State University.

## Repository Contents

The repository is organized into the following directories and files:

| Directory/File | Description |
|---|---|
| `hardware/` | Hardware component documentation and design files. |
| `hardware/components.md` | Hardware component descriptions and prototype connections. |
| `hardware/schematics/` | System circuit schematic and PCB design layout. |
| `src/` | ESP32 prototype source code. |
| `images/` | Conceptual design sketches and project visuals. |
| `README.md` | Project overview and technical documentation. |

## Project Objectives

- Detect obstacles approaching from the front, left, and right directions.
- Measure object distance using VL53L1X Time-of-Flight sensors.
- Provide tactile feedback through coin vibration motors.
- Use an ESP32 microcontroller to process sensor measurements and control feedback.
- Develop a complementary sensor-equipped walking stick for ground-level obstacle awareness.
- Design a portable, low-cost assistive system.

## System Architecture

The system consists of four primary subsystems:

1. **Sensing:** VL53L1X ToF sensors measure the distance of nearby objects.
2. **Processing:** An ESP32 microcontroller collects sensor data and determines obstacle proximity.
3. **Haptic Feedback:** Coin vibration motors communicate obstacle proximity through tactile alerts.
4. **Power Management:** A battery-powered supply and voltage regulation support the electronic components.

The overall design incorporates three sensors on the hat for directional detection and an additional sensor on the walking stick.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 Development Board | Embedded system processing and control. |
| VL53L1X ToF Sensors | Distance measurement and obstacle detection. |
| TCA9548A I2C Multiplexer | Enables communication with multiple sensors sharing the same default I2C address. |
| ULN2003 Driver | Provides a driver interface for controlling vibration motor loads. |
| Coin Vibration Motors | Provide tactile feedback. |
| MT3608 DC-DC Converter | Boosts input voltage for the system power supply. |
| AA Battery Pack | Provides portable power. |
| Bucket Hat | Wearable sensor mounting platform. |
| Walking Stick | Complementary ground-level obstacle detection platform. |

## Software & Communication

The embedded system was designed around continuous sensor measurement and motor control.

**Technologies and interfaces:**

- C/C++ with Arduino framework
- ESP32 microcontroller programming
- I2C communication
- GPIO motor control
- UART serial debugging
- Distance threshold detection
- Sensor timeout handling

### Single-Sensor Prototype Implementation

A single-sensor prototype was developed to evaluate distance measurement and vibration motor activation using the ESP32 and VL53L1X sensor.

The prototype:

- Initializes the VL53L1X sensor.
- Collects continuous distance measurements.
- Displays measurements through the serial monitor.
- Activates the vibration motor when an object is detected within a 200 mm threshold.
- Disables the motor when the sensor reports a timeout.

### Control Logic

The prototype follows a continuous measurement and feedback process:

1. Initialize the ToF sensor and motor output.
2. Read the measured object distance.
3. Check for sensor timeouts.
4. Compare the measured distance against the predefined threshold.
5. Activate or deactivate the vibration motor.
6. Repeat the measurement cycle.

## Engineering Considerations

Several engineering challenges and design considerations were addressed throughout the project:

- Managing communication between multiple ToF sensors sharing the same default I2C address.
- Maintaining stable voltage levels across sensors, microcontroller, and motors.
- Controlling motor loads without exceeding microcontroller GPIO current limits.
- Managing sensor timeouts and unreliable distance measurements.
- Integrating electronic components into a compact wearable platform.
- Maintaining portability while considering battery life and power consumption.

## Testing & Development Approach

The project development and testing approach included:

- Individual component testing.
- Single-sensor integration with the ESP32.
- Multi-sensor system design and integration considerations.
- Vibration motor control testing.
- Power system design considerations.
- Sensor calibration and reliability considerations.
- Mechanical integration into the wearable platform.

The included source code documents the single-sensor prototype, demonstrating distance measurement, threshold-based motor activation, and sensor timeout handling.

The complete multi-sensor system design is documented separately from the single-sensor prototype implementation.

## Future Development

Potential areas for further development include:

- Multi-sensor integration and calibration.
- Direction-specific vibration feedback.
- Graduated vibration intensity based on obstacle distance.
- Improved power management and battery efficiency.
- Integration of the complementary walking stick.
- Additional system testing and validation.

## Project Visual Documentation

The repository includes conceptual design sketches, system circuit schematics, and PCB design documentation illustrating the hardware architecture, circuit design, PCB layout, and wearable system configuration.

These visuals document the team's collaborative design process and hardware development work.

## Project Team

**Senior Design Project I — Jackson State University**

- Kali Mitchell
- Darrius Scott
- Josiah Osula
- Lia Smith

**Project Advisor:** Dr. Kamal Ali

This project was completed as a collaborative engineering effort. The repository documents the team's system design, hardware architecture, circuit documentation, and single-sensor prototype development.

---

**Project Area:** Computer Engineering | Electronics Design | Embedded Hardware | Assistive Technology
