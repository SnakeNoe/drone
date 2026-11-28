# ESP32 Quadcopter

A personalized mid-range quadcopter (not professional-grade, but not a toy either) and its remote control, designed and built from scratch around ESP32 microcontrollers.

> **Status:** gathering components. The frame is assembled with motors and propellers already mounted.

---

## Bill of Materials

### Drone

| Component | Alias | Model / Specs | Qty | Role |
| :--- | :--- | :--- | :---: | :--- |
| Frame | Drone body | MARK4 HD 5", 240 mm wheelbase, 3K carbon fiber (includes 3D-printed camera cage, GoPro-style mount and rear antenna mount) | 1 | Main structure |
| Motors | Motors | MT2204 2300KV brushless | 4 | Propulsion |
| Propellers | Propellers | 5030 tri-blade, 5" (2 CW marked "R" + 2 CCW) | 4 | Thrust |
| ESCs | Motor speed controllers | LittleBee 30A (BLHeli_S, 2–4S, OPTO) | 4 | One speed controller per motor |
| Power distribution board (PDB) | Power splitter board | PDB-XT60 (3–6S) with 5V and 12V BEC | 1 | Splits battery power to the 4 ESCs and provides regulated 5V |
| Flight controller | Drone brain | Seeed Studio XIAO ESP32S3 (with external antenna) | 1 | Runs the stabilization logic and receives commands from the remote |
| IMU | Accelerometer & gyroscope | GY-521 (MPU-6050) | 1 | Measures the drone's tilt and rotation |
| Barometer | Altitude sensor | GY-BMP280 module (3.3V, I2C) | 1 | Measures altitude changes for altitude hold |
| GPS + compass | GPS & compass | HGLRC M100-5883 (M10 chip, QMC5883 compass, 21×21 mm, ~7.7 g, cable included) | 1 | Position and heading |
| Flight battery | Drone battery | LiPo 3S 11.1V 3300mAh 60C, XT60, 12AWG leads | 1 | Main power source |
| Battery strap | Battery strap | Gemfan | 1 | Holds the battery on the frame |

#### Electronics support

| Item | Alias | Specs | Qty | Role |
| :--- | :--- | :--- | :---: | :--- |
| Capacitor | Noise filter capacitor | Electrolytic 470 µF, 35V, low ESR, 105 °C | 2 | Soldered on the PDB battery input to absorb voltage spikes from the ESCs |
| Resistor | Battery voltage divider resistor | 10 kΩ, 1/4 W, metal film 1% | 1 | Battery voltage divider (upper leg) |
| Resistor | Battery voltage divider resistor | 2.7 kΩ, 1/4 W, metal film 1% | 1 | Battery voltage divider (lower leg) |

#### Mounting (stack)

| Item | Alias | Specs | Qty | Role |
| :--- | :--- | :--- | :---: | :--- |
| Perfboard | Bed (board for the brain and sensors) | Double-sided FR4, 2.54 mm pitch, 5×7 cm, 1.6 mm; cut to ~40×40 mm | 2 | Base where the flight controller, IMU and barometer are soldered |
| Stack screws | Long stack screws | M3 × 25 mm (from frame kit) | 4 | Go up from under the bottom plate through the whole stack |
| Plastic spacers | Plastic cylinders | 5.8 mm tall, M3 (from frame kit, snapped off their frames) | 8 | Keep the PDB off the carbon and separate PDB from the bed |
| Anti-vibration grommets | Anti-vibration rubbers | M3 to M3 silicone grommets | 4 (pack) | Isolate the IMU from motor vibration |
| Lock nuts | Nylon nuts | M3 nylon lock nuts | 4 (pack) | Close the stack on top of the bed |

Stack, bottom to top: bottom plate → spacer → PDB → spacer → bed (on grommets) → nylon nut. The top plate does not touch the stack.

#### Wiring & connectors

| Item | Alias | Specs | Qty |
| :--- | :--- | :--- | :---: |
| Silicone wire | Thick power wire | 12AWG, 10 cm | 5 |
| Silicone wire | Thin power wire | 20AWG | 1 roll |
| Silicone wire | Signal wire | 26AWG, 3 colors, 1 m each | 3 m |
| JST-XH pigtails | Small white 2-pin connectors | 2-pin, male/female pairs | 5 |
| XT60 connector | Yellow battery connector | Female | 2 |

#### Charging

| Item | Alias | Specs | Qty |
| :--- | :--- | :--- | :---: |
| Charger | Battery charger | B6neo+ with adapters | 1 |

### Remote Control

| Component | Alias | Model / Specs | Qty |
| :--- | :--- | :--- | :---: |
| Transmitter MCU | Remote brain | ESP32 Development Board | 1 |
| Inputs | Control sticks | Analog dual-axis joysticks (pitch, roll, yaw, throttle) | 2 |
| Voltage regulator | Voltage reducer | Mini360 buck converter (step-down to 5V/3.3V) | 1 |
| Battery | Remote battery | 2S1P 18650 Li-ion pack (7.4V) | 1 |

---

## System Diagram

### Drone

```
              +----------------------------------+
              |   LiPo 3S 11.1V 3300mAh 60C      |
              +----------------+-----------------+
                               | XT60 (12AWG)
              +----------------v-----------------+
              |  PDB-XT60  (power distribution)  |
              |  + 470uF capacitor               |
              |  battery out x4       5V BEC     |
              +---+-------+-------+-------+---+--+
                  |       |       |       |   |
                  |       |       |       |   +--5V--> [ XIAO ESP32S3 ] <---> [ GY-521 MPU-6050 ]
                  |       |       |       |             flight     |         gyroscope + accelerometer
                  |       |       |       |             controller |
                  |       |       |       |                |       +<----> [ GY-BMP280 ]
                  |       |       |       |                |       |        barometer
                  |       |       |       |                |       +<----> [ HGLRC M100-5883 ]
                  |       |       |       |                |       |        GPS + compass
                  |       |       |       |                |       +<----- battery voltage sense
                  |       |       |       |                |               (10k / 2.7k divider)
                  |       |       |       |                |
                  |       |       |       |                | motor speed signal (x4)
                  v       v       v       v                |
               [ESC 1] [ESC 2] [ESC 3] [ESC 4] <-----------+
                  |       |       |       |
                 M1      M2      M3      M4
          MT2204 2300KV brushless motors + 5" propellers
```

### Remote Control

```
[ 2S1P 18650 Li-ion 7.4V ] ---> [ Mini360 buck converter ] ---5V---> [ ESP32 ]
                                                                         ^
                                                                         |
                                                       [ 2x analog dual-axis joysticks ]
                                                         throttle, yaw, pitch, roll
```

### Link between both

```
[ Remote control ESP32 ]  ))) 2.4 GHz wireless link (((  [ Drone XIAO ESP32S3 ]
```

---

## Proposed Features

### Drone
- [ ] Stabilized flight using the gyroscope/accelerometer
- [ ] Independent control of each of the 4 brushless motors (individual ESCs)
- [ ] GPS positioning
- [ ] Altitude hold using the barometer
- [ ] Battery voltage monitoring (land before over-discharging the LiPo)
- [ ] High-capacity battery for a decent flight time
- [ ] Onboard camera streaming smooth, good-quality real-time video to the remote control

### Remote Control
- [ ] Wireless control of the drone
- [ ] High-capacity battery
- [ ] Live video display from the drone's camera
- [ ] First prototype: breadboard with 4 buttons
