
# Hardware Components

## Project Overview

The Wearable Proximity Awareness Hat (WPAH) uses embedded electronics and distance-sensing technology to detect nearby obstacles and provide tactile feedback.

The following components were selected for the proposed system design and prototype development.

## Component List

| Component | Function |
|---|---|
| ESP32 Development Board | Processes sensor measurements and controls system outputs. |
| VL53L1X Time-of-Flight Sensor | Measures the distance of nearby objects using infrared light. |
| TCA9548A I2C Multiplexer | Allows multiple sensors with the same default I2C address to communicate with the ESP32. |
| ULN2003 Motor Driver | Provides a driver interface for controlling vibration motors. |
| Coin Vibration Motor | Provides tactile alerts when obstacles are detected. |
| MT3608 DC-DC Converter | Boosts the input voltage to a higher regulated output. |
| AA Battery Pack | Provides portable power to the system. |
| Bucket Hat | Serves as the wearable mounting platform. |
| Walking Stick | Provides a complementary platform for ground-level obstacle detection. |

## Prototype Configuration

The documented single-sensor prototype uses:

- ESP32 development board
- VL53L1X Time-of-Flight sensor
- Coin vibration motor
- ULN2003 motor driver

The prototype code uses the following ESP32 connections:

| Signal | ESP32 Pin |
|---|---|
| I2C SDA | GPIO 21 |
| I2C SCL | GPIO 22 |
| Motor Driver Input | GPIO 25 |

## Sensor Operation

The VL53L1X sensor measures the distance between the device and nearby objects.

The prototype compares the measured distance against a 200 mm threshold.

- Below 200 mm: vibration motor activates.
- At or above 200 mm: vibration motor deactivates.
- Sensor timeout: vibration motor is turned off.

## Design Considerations

- Multiple VL53L1X sensors require I2C address management.
- The TCA9548A multiplexer supports communication with multiple sensors.
- Motor loads should be driven through an appropriate driver circuit rather than directly from ESP32 GPIO pins.
- Voltage regulation must provide suitable operating voltages for each component.
- Battery capacity and power consumption affect overall operating time.

## Documentation Notes

This document includes components specified in the overall project design. The prototype configuration identifies the hardware associated with the documented single-sensor test code.

The complete multi-sensor system should not be considered fully implemented or validated based solely on the single-sensor prototype.
