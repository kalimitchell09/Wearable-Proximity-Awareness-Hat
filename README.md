
# Wearable Proximity Awareness Hat (WPAH)

## Project Overview

The Wearable Proximity Awareness Hat (WPAH) is an assistive technology project designed to improve spatial awareness and obstacle detection for individuals with visual impairments.

The system uses Time-of-Flight (ToF) distance sensors to detect nearby objects and communicates obstacle proximity through vibration-based haptic feedback. The design focuses on detecting obstacles at head and upper-body level, complementing traditional mobility aids.

This project was developed as part of a collaborative Senior Design engineering project at Jackson State University.

## Project Objectives

- Detect obstacles approaching from the front, left, and right directions.
- Measure object distance using VL53L1X Time-of-Flight sensors.
- Provide tactile feedback through coin vibration motors.
- Use an ESP32 microcontroller to process sensor measurements and control feedback.
- Develop a complementary sensor-equipped walking stick for ground-level obstacle awareness.
- Design a portable, low-cost assistive system.

## System Architecture

The proposed system consists of four primary subsystems:

1. **Sensing:** VL53L1X ToF sensors measure the distance of nearby objects.
2. **Processing:** An ESP32 microcontroller collects sensor data and determines obstacle proximity.
3. **Haptic Feedback:** Coin vibration motors communicate obstacle detection through tactile alerts.
4. **Power Management:** A battery-powered supply and voltage regulation support the electronic components.

The design incorporates three sensors on the hat for directional detection and an additional sensor on the walking stick.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Embedded system processing and control |
| VL53L1X ToF Sensors | Distance and obstacle detection |
| TCA9548A I2C Multiplexer | Enables communication with multiple sensors |
| ULN2003 Driver | Controls vibration motor loads |
| Coin Vibration Motors | Provides tactile feedback |
| MT3608 DC-DC Converter | Voltage boosting and regulation |
| AA Battery Pack | Portable power source |
| Bucket Hat | Wearable sensor platform |
| Walking Stick | Complementary ground-level obstacle detection |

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

### Prototype Implementation

A single-sensor prototype was developed to test distance measurement and vibration motor activation.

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
4. Compare the distance against the predefined threshold.
5. Activate or deactivate the vibration motor.
6. Repeat the measurement cycle.

## Engineering Considerations

Several engineering challenges and design considerations were identified:

- Managing communication between multiple ToF sensors sharing the same default I2C address.
- Maintaining stable voltage levels across sensors, microcontroller, and motors.
- Controlling motor loads without exceeding microcontroller GPIO current limits.
- Managing sensor timeouts and unreliable distance measurements.
- Integrating electronic components into a compact wearable platform.
- Maintaining portability while considering battery life and power consumption.

## Testing & Development

The project development plan included:

- Individual component testing.
- Single-sensor integration with the ESP32.
- Multi-sensor integration.
- Vibration motor control testing.
- Power system integration.
- Sensor calibration and reliability testing.
- Mechanical integration into the wearable platform.

The included prototype code demonstrates single-sensor distance measurement and threshold-based vibration motor control.

## Future Development

Potential development areas include:

- Multi-sensor integration and calibration.
- Direction-specific vibration feedback.
- Graduated vibration intensity based on obstacle distance.
- Improved power management and battery efficiency.
- Integration of the complementary walking stick.
- Additional system testing and validation.

## Project Team

**Senior Design Project I — Jackson State University**

- Kali Mitchell
- Darrius Scott
- Josiah Osula
- Lia Smith

**Project Advisor:** Dr. Kamal Ali

This project was completed as a collaborative engineering effort. The repository documents the team's project design and prototype development.

---

**Project Area:** Computer Engineering | Embedded Systems | Assistive Technology
