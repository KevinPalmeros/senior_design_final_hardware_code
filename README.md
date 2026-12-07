# Posture Pulse — Wearable Hardware & Embedded Firmware

**Kennesaw State University | Computer Engineering Senior Design | January–December 2024**  
**Hardware Lead:** Kevin Palmeros (Code Crusaders, three-person engineering team)

Posture Pulse is a wearable prototype for monitoring upper-body posture using motion sensors, embedded signal processing, wireless data transmission, and vibration feedback.

**Recognition:** Dean's Elevator Pitch Honorable Mention — Fall 2024 SPCEET Senior Design Expo (team award).

## Hardware Design & Prototyping

### Custom PCB — EasyEDA

<p align="center">
  <img src="posture-pulse-pcb.png" alt="Original custom PCB layout designed in EasyEDA" width="480">
</p>

I independently designed and routed the approximately 61 × 57 mm PCB to consolidate the Pico W, sensor interfaces, I2C multiplexer, and vibration motor circuitry into a compact assembly.

### Electronic Circuit Schematic

<p align="center">
  <img src="posture-pulse-schematic.png" alt="Original EasyEDA schematic showing sensor interfaces, multiplexer, Pico W, and motor drive circuitry" width="850">
</p>

I integrated multiple MPU6050 sensors through a TCA9548A multiplexer and implemented a transistor-switched vibration motor circuit with flyback protection.

### Wearable Prototype

<p align="center">
  <img src="posture-pulse-prototype.jpg" alt="Physical Posture Pulse wearable prototype with sensor modules, PCB, wiring, and portable battery" width="700">
</p>

The team's completed wearable prototype integrates five motion sensors. Three monitor shoulder and upper-back posture, while two are associated with elbow movement and visualization. I led the hardware assembly, soldering, integration, and testing.

## Firmware & Technical Contributions

- Developed MicroPython firmware for motion acquisition, baseline calibration, moving-average filtering, and posture detection.
- Used a 400 kHz I2C bus and channel selection to interface with multiple MPU6050 modules.
- Implemented 500 Hz PWM haptic feedback using a transistor-switched coin vibration motor.
- Implemented Wi-Fi connectivity, HTTP data transmission, and request retry logic.
- Coordinated hardware integration with teammates responsible for the server and 3D model.

## Hardware Components

| Component | Function |
|---|---|
| Raspberry Pi Pico W (RP2040) | Embedded processing and Wi-Fi |
| MPU6050 (5 modules) | Motion sensing |
| TCA9548A | I2C multiplexer |
| Custom EasyEDA PCB | Module interconnection and integration |
| 2N2222 and 1N4007 | Motor switching and flyback protection |
| Coin vibration motor | Haptic feedback |
| Portable battery | Prototype power |

## Firmware Files

| File | Function |
|---|---|
| `main.py` | Sensor acquisition, calibration, posture detection, and data transfer |
| `MPU1.py` | MPU6050 driver, validation, and moving-average filtering |
| `Multiplexer.py` | I2C channel selection |
| `CoinMotor.py` | PWM vibration motor control |
| `wifi.py` | Local network configuration |
| `wifi_connect.py` | Wi-Fi connection helper |

## Running the Prototype

The hardware firmware is intended for a Raspberry Pi Pico W running MicroPython, with the sensor modules, multiplexer, and motor driver connected according to the schematic.

Configure the Wi-Fi network name, password, and server base URL for your own development environment before running the firmware. Keep real network credentials local and out of the public repository. The server must be running and reachable from the Pico W.

## Project Results and Limitations

The team demonstrated motion monitoring, data transfer to the dashboard, and vibration feedback. Sensor sensitivity required filtering and threshold tuning. Future iterations would benefit from a more compact enclosure, protected wiring, improved fit, lower component cost, and quantitative validation of posture detection.

## Related Team Repositories

- [Server/backend — Ryan Jewett](https://github.com/ryanjewett/senior_design_final_code)
- [3D models — Xavier Howell](https://github.com/XavierHowell/senior_design_3d_models)

The visuals are from the original Code Crusaders senior design project report, December 2024. The PCB and schematic represent my individual hardware design work; the physical wearable is the team's integrated prototype.
