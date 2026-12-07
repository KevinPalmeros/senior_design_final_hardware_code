
# Posture Pulse | Wearable Posture Monitoring System

**Kennesaw State University — Computer Engineering Senior Design**

January 2024 – December 2024

**Award:** Dean's Elevator Pitch Honorable Mention — Fall 2024 SPCEET Senior Design Expo.

## Project Overview

Posture Pulse is a wearable posture monitoring system that integrates motion sensors, embedded firmware, wireless communication, and haptic feedback to encourage improved upper-body posture.

## My Contributions

As hardware lead of a three-person engineering team, I:

- Independently designed and routed a custom 61 × 57 mm PCB using EasyEDA.
- Integrated five MPU6050 motion sensors using a TCA9548A I2C multiplexer.
- Developed MicroPython firmware for sensor acquisition, baseline calibration, moving-average filtering, and posture detection.
- Implemented transistor-controlled vibration motor feedback using 500 Hz PWM.
- Implemented Wi-Fi communication and HTTP-based sensor data transmission.
- Led hardware assembly, soldering, prototyping, testing, and troubleshooting.

## Hardware Components

| Component | Purpose |
|---|---|
| Raspberry Pi Pico W | Embedded processing and Wi-Fi |
| MPU6050 (×5) | Motion sensing |
| TCA9548A | I2C multiplexing |
| Custom PCB | Hardware integration |
| 2N2222 | Motor switching |
| 1N4007 | Flyback protection |
| Coin vibration motor | Haptic feedback |

## Technologies

- EasyEDA
- MicroPython
- I2C (400 kHz)
- PWM (500 Hz)
- Wi-Fi and HTTP
- Moving-average filtering
- Sensor calibration

## Repository Structure

| File | Description |
|---|---|
| main.py | Main firmware and posture monitoring logic |
| MPU1.py | MPU6050 sensor driver and filtering |
| Multiplexer.py | I2C multiplexer control |
| CoinMotor.py | PWM vibration motor control |
| wifi.py | Local Wi-Fi configuration |
| wifi_connect.py | Wireless network connection |

## Configuration

Configure your local Wi-Fi credentials and server address before running the firmware on the Raspberry Pi Pico W.

Do not commit real network credentials to the public repository.

## Related Project Repositories

- [Server and application backend](https://github.com/ryanjewett/senior_design_final_code)
- [3D models](https://github.com/XavierHowell/senior_design_3d_models)

## Project Status

Completed academic engineering prototype, December 2024.

Developed by Code Crusaders at Kennesaw State University.
