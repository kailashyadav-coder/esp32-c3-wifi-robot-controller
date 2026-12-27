# ESP32-C3 Wi-Fi Temporary Controller for 4WD Robo Soccer / Sumo Bot

![Status](https://img.shields.io/badge/Status-Work%20in%20Progress%20%2F%20Prototype-orange)
![Platform](https://img.shields.io/badge/Platform-ESP32--C3%20Super%20Mini-blue)
![Framework](https://img.shields.io/badge/IDE-Arduino%20IDE%202.3.11-00979D)

A low-cost, temporary smartphone Wi-Fi fallback controller built with an **ESP32-C3 Super Mini** and dual **BTS7960 (IBT-2)** motor drivers.

This project was designed as a practical backup solution for student robotics teams competing in **Robo Soccer** or **Robo Sumo** who do not have access to a dedicated RC transmitter (such as a **FlySky FS-i6**) or custom ESCs. Instead of requiring external radio gear, the ESP32-C3 hosts its own local Wi-Fi access point and serves a mobile web controller directly in a phone browser.

---

## Current Project Status

**Work in Progress (Hardware Debugging)**  
The firmware compiles, uploads, and runs successfully on the bare ESP32-C3 Super Mini board. Full chassis and motor-load testing are currently paused while resolving hardware layout, antenna clearance, and power-distribution issues.

---

## Hardware Components

* **Microcontroller:** ESP32-C3 Super Mini (`V1601` board)
* **Motor Drivers:** 2 × BTS7960 (IBT-2) high-current H-bridge modules
* **Motors:** 4 × Johnson 12V DC geared motors (300 RPM)
* **Power Source:** 3S LiPo battery (11.1V nominal / 12.6V max)
* **Logic Regulation:** DC-DC Buck Converter (12V to regulated 5V)
* **Control Interface:** Android smartphone browser over Wi-Fi

---

## Pin Configuration

| ESP32-C3 Super Mini Pin | BTS7960 Module | Function |
| :--- | :--- | :--- |
| `GPIO0` | Driver #1 (Left) `RPWM` | Left side forward PWM |
| `GPIO1` | Driver #1 (Left) `LPWM` | Left side reverse PWM |
| `GPIO6` | Driver #2 (Right) `RPWM` | Right side forward PWM |
| `GPIO7` | Driver #2 (Right) `LPWM` | Right side reverse PWM |
| `3.3` | Both Drivers `VCC`, `R_EN`, `L_EN` | 3.3V logic power & enable |
| `GND` | Both Drivers `GND` | Common logic ground |

* **Motor Arrangement:** Front-left and rear-left motors wired in parallel to Driver #1; front-right and rear-right motors wired in parallel to Driver #2.
* `R_IS` and `L_IS` current-sense pins are left unconnected in this prototype.
* *Note:* The ESP32-C3 Super Mini GPIOs are **not 5V-tolerant**; logic power and enables are tied to the `3.3` pin rather than 5V.

---

## Software & Wi-Fi Control Setup

* **Arduino IDE:** `2.3.11` (Windows)
* **Board Package:** `esp32` by Espressif Systems (`3.3.12`)
* **Selected Board:** `ESP32C3 Dev Module`
* **USB CDC On Boot:** `Enabled` (required for Serial Monitor output over native USB)

### Hotspot Credentials
* **SSID:** `ROBOT_CONTROL`
* **Password:** `robot123`
* **Web UI URL:** `http://192.168.4.1`

### Control Features
* Browser-based directional buttons (Forward, Backward, Left, Right, Stop)
* Disconnect / command-timeout failsafe (`stopMotors()` triggers automatically if no command is received within the timeout window)

---

## What Works vs. Known Issues

### What Works
* Firmware compiles and uploads cleanly (`100% written`, hash verified).
* Bare ESP32-C3 Super Mini boots reliably and prints diagnostic output over USB Serial at `115200` baud.
* Wi-Fi SoftAP (`ROBOT_CONTROL`) and lightweight web server architecture function without external RC hardware.

### Known Issues & Hardware Lessons Learned
1. **Wi-Fi Antenna Blockage:** Mounting perfboard strips, jumper wires, or metal heatsinks close to the ESP32-C3 Super Mini's red ceramic antenna severely degrades the 2.4 GHz signal. Keep 2–3 cm of open air around the antenna edge.
2. **Board Heating & Short Risk:** Resting exposed underside solder joints directly over the aluminum heatsink of a BTS7960 module creates a high risk of short circuits and regulator overheating. Always isolate the microcontroller on a non-conductive standoff or plastic base.
3. **Boot-Time Motor Jerk:** Because `R_EN` and `L_EN` are permanently tied to `3.3V`, floating PWM pins during the brief boot window can cause the motors to twitch on power-up. Adding external **10 kΩ pull-down resistors** from `RPWM`/`LPWM` to `GND` keeps inputs cleanly at `0V` during reset.
4. **High-Current Parallel Verification:** Running two Johnson 12V DC geared motors in parallel per BTS7960 requires verifying exact stall current ratings and using an appropriately rated inline fuse on the 3S LiPo line.

---

## Planned Next Steps

- [ ] Rebuild the signal distribution perfboard with clean insulation and no exposed tape joints.
- [ ] Mount the ESP32-C3 Super Mini on non-conductive standoffs with full clearance around the red ceramic antenna.
- [ ] Add 10 kΩ pull-down resistors on all four PWM lines (`GPIO0`, `GPIO1`, `GPIO6`, `GPIO7`).
- [ ] Verify buck converter output (`5.0V`) and continuity checks before reconnecting the 3S LiPo battery.
- [ ] Complete full-load drive tests and lower Wi-Fi TX power in firmware (`WIFI_POWER_8_5dBm`) to reduce heat during extended matches.

---

## Author

Built and documented by **Kailash Yadav** (`kailashyadav-coder`)  
B.Tech ECE Student | Robotics & Embedded Systems Enthusiast
