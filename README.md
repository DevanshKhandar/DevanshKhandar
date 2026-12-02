# Devansh Khandar

**Robotics, Embedded Avionics & Data Pipelines**  
B.Tech in Electronics & Telecommunication (Honors in AI/ML) — **DJ Sanghvi College of Engineering, Mumbai**

[![Portfolio](https://img.shields.io/badge/Portfolio-devanshkhandar--portfolio.vercel.app-00bcd4?style=flat-square)](https://devanshkhandar-portfolio.vercel.app/)
[![Resume](https://img.shields.io/badge/Resume-Robotics_%26_Systems_(PDF)-2ea44f?style=flat-square)](./Devansh_Resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Devansh_Khandar-0a66c2?style=flat-square)](https://www.linkedin.com/in/devansh-khandar-9573a521a/)
[![Email](https://img.shields.io/badge/Email-devansh.khandar18%40gmail.com-ea4335?style=flat-square)](mailto:devansh.khandar18@gmail.com)

---

### What I Build

I work across physical hardware, sensor calibration, closed-loop control, and the Python data/validation pipelines that keep experimental measurements trustworthy:

* **Avionics & Closed-Loop Actuation (`DJS ARYA` — Electronics Senior):** Designed multi-layer Altium PCBs, SimpleFOC closed-loop BLDC descent actuation with encoder feedback, and a live 1 km XBee telemetry & antenna-tracking ground station — earning **World #10** & the **2026 Mark Walker Best Ground Station Award** at AAS/NASA International CanSat and **All India Rank 1** at ISRO/IN-SPACe CanSat India.
* **Sensor Calibration & Hardware DAQ (`Prama Instruments`):** Integrated 7+ meteorological sensors plus a custom 3D-printed 8-direction Hall-sensor wind vane with automated MySQL logging, REST APIs, and a Python statistical anomaly-detection & calibration pipeline (+20% usable data reliability).
* **Data Pipelines & Benchmarking (`i-RAGE`):** Built a memory-optimized Python/PyArrow pipeline processing **4+ GB (2.4M+ samples)** of high-frequency order-book data with automated schema/drift validation across 20+ benchmark runs.

---

### Featured Repositories

| Repository | Focus | Stack |
| :--- | :--- | :--- |
| [**Autonomous-Drone-Navigation-Charging**](https://github.com/DevanshKhandar/Autonomous-Drone-Navigation-Charging) | Custom quadrotor flight controller (cascaded Angle/Rate PID over MPU6050 DMP), live WebSocket PID tuning UI & Edge Impulse pod detection (**Top 5**, TSEC Tech-a-Thon) | `C/C++` `ESP32` `MPU6050` `Edge Impulse` `WebSockets` |
| [**Autonomous-Safari-Navigation-System**](https://github.com/DevanshKhandar/Autonomous-Safari-Navigation-System) | Distributed 3-node ESP32 autonomous rover, 5-sensor weighted PID steering (`TB6612FNG`), custom KiCad PCB, GPS/RFID checkpoint reporting & Socket.io telemetry | `C++` `ESP32-CAM` `KiCad` `Node.js` `Socket.io` |
| [**Weather-monitoring-station**](https://github.com/DevanshKhandar/Weather-monitoring-station) | 8-channel rotary wind vane, `4-20 mA` anemometer signal conditioning (MA/EMA filters), 18-bit LTR390 UV/ALS driver & custom 3D-printed `.stl` housings | `Embedded C++` `ESP32` `I2C` `3D CAD` |
| [**AI-Based-Solar-Powered-Farm-Surveillance**](https://github.com/DevanshKhandar/AI-Based-Solar-Powered-Farm-Surveillance) | Real-time edge-AI wildlife intrusion detection (`<200 ms` latency, `92%` accuracy) with solar BMS & automated MQTT deterrents | `Python` `Raspberry Pi` `Coral TPU` `MobileNet-SSD` `MQTT` |
| [**iRage-Short-Horizon-Return-Prediction-Challenge**](https://github.com/DevanshKhandar/iRage-Short-Horizon-Return-Prediction-Challenge) | Low-RAM batched Parquet pipeline (`4+ GB`, `2.4M+` rows), LOB microstructure features, `GroupKFold` benchmarking & automated verification suite | `Python` `PyArrow` `NumPy` `Pandas` `LightGBM` |
| [**Obstacle-Avoiding-Robot**](https://github.com/DevanshKhandar/Obstacle-Avoiding-Robot) | 180-degree servo-swept ultrasonic mapping and sub-100 ms reactive path-selection firmware | `Embedded C` `Arduino` `HC-SR04` |

---

### Technical Stack

* **Languages:** Python, C, C++
* **Robotics, Sensing & Control:** PID Control, SimpleFOC (BLDC), Kalman & Complementary Filtering, IMU/Encoder Integration, Sensor Calibration, Simulink, *Modern Robotics* & *Robotics Perception* (Coursework)
* **Embedded & Hardware:** Teensy 4.1, ESP32 / ESP32-CAM, Raspberry Pi, Google Coral, Altium Designer, KiCad, Fusion 360, XBee RF
* **Data & Scientific Computing:** NumPy, Pandas, PyArrow, Scikit-learn, LightGBM, Matplotlib, Linux (Ubuntu), Git/GitHub
