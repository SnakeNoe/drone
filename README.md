# Drone
Quadcopter

# Custom ESP32-Based FPV Quadcopter

An open-source, custom-built FPV quadcopter and dedicated remote transmitter built from scratch. The flight controller logic and radio communication are powered by two **ESP32** microcontrollers communicating via the low-latency **ESP-NOW** protocol.

---

## Hardware Specifications & Bill of Materials (BOM)

### Quadcopter Unit
* **Frame:** MARK4 5-inch (240mm wheelbase, 3K Carbon Fiber)
* **Flight Controller (MCU):** ESP32 Development Board
* **IMU / Gyroscope:** MPU6050 (6-axis Accelerometer & Gyroscope module)
* **Power Distribution:** PDB-XT60 (Integrated 5V/12V BEC)
* **ESCs:** Quattro 4-in-1 20A x 4 ESC
* **Motors:** 4x MT2204 2300KV Brushless Motors
* **Propellers:** 4x 5030 3-Blade Propellers (CW & CCW)
* **Flight Battery:** 3S LiPo 11.1V 3300mAh (High Discharge)

### Remote Transmitter (Control Unit)
* **Transmitter MCU:** ESP32 Development Board
* **Inputs:** 2x Analog Dual-Axis Joysticks (Pitch, Roll, Yaw, Throttle)
* **Voltage Regulator:** Mini360 Buck Converter (Step-Down to 5V/3.3V)
* **Transmitter Battery:** 2S1P 18650 Li-ion Battery Pack (7.4V)

---

## System Architecture & ASCII Diagram

# ===================================================================================
1. REMOTE TRANSMITTER

[ 2S1P 7.4V Li-ion ]
|
+---> [ Mini360 Buck Converter ]
|
+---> 5V ---> [ ESP32 (TX) ]
|
+---> [ Dual Analog Joysticks ] ----------------(ADC Inputs)----------------| (Throttle, Roll, Pitch, Yaw)
|
+---> ESP-NOW Protocol
|
+---> (2.4 GHz Low Latency Wireless)
|
# ===================================================================================
2. QUADCOPTER

# [ 3S 11.1V LiPo Battery ]
|
+---> [ PDB-XT60 ]
|
+---> Direct VBat ---> [ Quattro 4-in-1 20A ESC ]
|                              |
|                              +---> [ 4x MT2204 Motors ]
|
+---> 5V Rail -------> [ ESP32 (RX / Flight Controller) ]
|
+--- (I2C) ---> [ MPU6050 IMU ]
|
+--- (PWM / DShot) ---> [ ESC Signal ]
|
---
## Connection Matrix

### Drone Electronics
| Component | Connected To | Connection Type / Pins |
| :--- | :--- | :--- |
| **PDB-XT60 Input** | 3S LiPo Battery | XT60 Connector |
| **Quattro 20A ESC Power** | PDB Power Pads | Direct VBat Soldering |
| **ESP32 Power** | PDB 5V Output | `5V` & `GND` Pins |
| **MPU6050 IMU** | ESP32 | `I2C` (SDA: GPIO 21, SCL: GPIO 22) |
| **ESC Signal Lines** | ESP32 | PWM Outputs (GPIOs 12, 14, 27, 33) |
| **Motors (x4)** | Quattro ESC | 3-Phase Wire Soldering |

### Remote Control
| Component | Connected To | Connection Type / Pins |
| :--- | :--- | :--- |
| **Mini360 Input** | 2S 7.4V Battery | Voltage Input (`IN+` / `IN-`) |
| **Mini360 Output** | Transmitter ESP32 | Regulated 5V to `VIN` & `GND` |
| **Joysticks (X/Y Axes)** | Transmitter ESP32 | Analog ADC Pins (GPIOs 32, 33, 34, 35) |
---

## Features & Wireless Communication

* **ESP-NOW Protocol:** Achieves ultra-low latency sub-10ms packet delivery without WiFi AP overhead.
* **Flight Stabilization Loop:** Reads MPU6050 sensor data via I2C, processes a custom PID loop on the ESP32, and calculates dynamic motor outputs for stable flight.
