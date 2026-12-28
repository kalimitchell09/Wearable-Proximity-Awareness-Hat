
# Hardware Components

## Project Overview

The Wearable Proximity Awareness Hat (WPAH) uses embedded electronics and distance-sensing technology to detect nearby obstacles and provide tactile feedback.

## Component List

| Component | Function |
|---|---|
| ESP32 Development Board | Processes sensor measurements and controls outputs. |
| VL53L1X ToF Sensor | Measures the distance of nearby objects. |
| TCA9548A I2C Multiplexer | Supports communication with multiple sensors. |
| ULN2003 Motor Driver | Provides a driver interface for vibration motors. |
| Coin Vibration Motor | Provides tactile feedback. |
| MT3608 DC-DC Converter | Boosts input voltage. |
| AA Battery Pack | Supplies portable power. |
| Bucket Hat | Wearable mounting platform. |
| Walking Stick | Complementary ground-level detection platform. |

## Single-Sensor Prototype Configuration

The documented prototype uses:

- ESP32 development board
- VL53L1X Time-of-Flight sensor
- Coin vibration motor
- ULN2003 motor driver

### ESP32 Pin Assignments

| Signal | ESP32 Pin |
|---|---|
| I2C SDA | GPIO 21 |
| I2C SCL | GPIO 22 |
| Motor Driver Input | GPIO 25 |

## Prototype Operation

The prototype compares measured distance against a 200 mm threshold.

- Below 200 mm: Motor activates.
- At or above 200 mm: Motor deactivates.
- Sensor timeout: Motor turns off.

## Engineering Considerations

- I2C address management for multiple sensors.
- Stable voltage regulation.
- Motor driver integration.
- Sensor timeout handling.
- Battery capacity and power consumption.

## Documentation Notes

The component list reflects the overall project design. The prototype configuration identifies the hardware associated with the documented single-sensor test code.
