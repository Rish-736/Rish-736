<div align="center">

# Rishit Sinha

**Electronics & Communication Engineering @ VIT Vellore** · B.Tech 2024–2028

<a href="https://github.com/Rish-736">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=560&lines=Embedded%20systems%20%C2%B7%20firmware%20%C2%B7%20control;Autonomous%20UAVs%20%E2%80%94%20ROS2%20%2F%20PX4%20%2F%20SLAM;Automotive%20E%2FE%20%E2%80%94%20CAN%20%C2%B7%20TSN%20%C2%B7%20harness%20design;From%20the%20schematic%20to%20the%20flight%20log" alt="what I work on" />
</a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rishit-sinha-126764335)
[![Email](https://img.shields.io/badge/Email-333333?style=flat&logo=gmail&logoColor=white)](mailto:rishitsinha007@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Rish-736)

</div>

I build embedded systems — mostly things that fly, drive, or have to keep working when something goes wrong. Firmware up close, control loops and signal processing on the side. Comfortable from the schematic to the flight log.

<!-- Optional: drop a real photo/render here for the strongest "this is a hardware person" signal.
     e.g. a 3D render of the gesture-drone PCB, or a bench shot of the swarm.
<p align="center"><img src="docs/banner.png" width="80%" /></p>
-->

---

### Right now

- Vice-Captain of **Team Ardra**, VIT's autonomous drone team — building the GPS-denied indoor search stack (ROS2 + PX4 + Cartographer SLAM) toward **NIDAR** and **ISDC 2027**.
- Extending **gnss-spoof-detect** from the Python simulator to an EKF with innovation monitoring, then a hardware bench demo on ESP32 + u-blox M8N.

### Recently

Spent summer 2026 at **Daimler Truck's innovation center (DTICI), Bengaluru** as a Wiring Harness Engineering intern. Main project was a feasibility study on **Structural Printed Wiring Harness** — replacing low-current Freightliner Cascadia door circuits with silver conductive-ink traces printed onto the trim. Wrote a Python tool to screen 20 circuits against current/thermal/trace-width limits, drew the KiCad layouts, designed a press-contact connector (**PIM-DT**) and qualified it to USCAR-2 / SAE J1455 with a full DFMEA, and presented it all at an executive design review.

---

### Skills

| | |
|---|---|
| **Languages** | C, C++, Embedded C, Python, MATLAB |
| **MCUs & RTOS** | ESP32, STM32, Teensy 4.1, Arduino, FreeRTOS |
| **Comms & protocols** | UART / I²C / SPI, CAN & SAE J1939, LIN, ESP-NOW, MQTT, Modbus-RTU/RS-485, BLE/Wi-Fi |
| **Automotive E/E** | Zonal E/E architecture, automotive Ethernet (100BASE-T1) & TSN, DFMEA, USCAR-2 / SAE J1455 |
| **Robotics & autonomy** | ROS2, PX4 / MAVROS, Cartographer SLAM, Gazebo |
| **Signals & ML** | NumPy/SciPy, scikit-learn, PyTorch, Kalman/EKF, CUSUM, dead-reckoning |
| **Hardware & EDA** | KiCad 9, Altium, Cadence Virtuoso, power electronics, op-amp signal conditioning, PCB bring-up |

---

### Projects

**[gnss-spoof-detect](https://github.com/Rish-736/gnss-spoof-detect)** · Python ⭐
Catches a UAV being GPS-spoofed by cross-checking the GNSS fix against IMU dead-reckoning and flagging the disagreement with a CUSUM detector. Jump and replay attacks: 100% detection. Clean flight: zero false alarms over 56 minutes. It also openly reports where it *fails* — slow walk-off drift under ~1 m/s slips past — which I'd rather document than hide.
<!-- image slot: residual/CUSUM plot -->

**[khoj](https://github.com/Rish-736/khoj)** · C++ / Python
A leaderless drone swarm that finds people by triangulating the RF off their phone — no leader, no central computer. Drones share signal readings over a mesh and converge together; kill one and its job gets re-auctioned in seconds. Verified on 5 ESP32 boards at 0% packet loss.

**[zonal-ee-analyzer](https://github.com/Rish-736/zonal-ee-analyzer)** · Python / SimPy
Compares zonal vs. legacy wiring for the Cascadia, Western Star 49X and Sprinter, and simulates a time-sensitive-networking scheduler. Headline result: a ~4500× reduction in worst-case brake-command latency using IEEE 802.1Qbu frame preemption. (Grew out of the Daimler work above.)

**[esp32-gesture-drone-pcb](https://github.com/Rish-736/esp32-gesture-drone-pcb)** · KiCad 9
A 2-layer PCB that *is* the quadcopter airframe — ESP32, four motor drivers, IMU and regulation, 47 components, routed to 0 DRC errors. No separate frame, no ratsnest of wires.
<!-- image slot: KiCad 3D render -->

**[fhss-anti-jam-telemetry](https://github.com/Rish-736/fhss-anti-jam-telemetry)** · ESP32 + CC1101
Frequency-hopping UAV telemetry with adaptive channel sensing and rendezvous recovery, built to survive jamming. Includes the anti-jam experiments to back it up.

**[V2V-Assisted Adaptive Cruise Control](https://github.com/Rish-736/V2V_Assisted-Predictive-Adaptive-Cruise-Control)** · C++ / MATLAB / Python
Two ESP32 "vehicles" over ESP-NOW: the lead broadcasts its braking, the follower fuses that with ultrasonic range and brakes *predictively* instead of reactively. An LQR+Kalman design holds the gap ~3.9× tighter than a PID cascade at equal effort, checked against a Python digital twin. (Control Systems course project, VIT.)

**[energy-edge-node](https://github.com/Rish-736/energy-edge-node)** · C++ / FreeRTOS
EcoStruxure-style energy edge node: INA226 power sensing → Modbus-RTU/RS-485 → MQTT dashboard, with demand-response load shedding. ESP32-based industrial IoT.

**[eog-channel-reduction-study](https://github.com/Rish-736/eog-channel-reduction-study)** · Jupyter / PyTorch
How few electrodes do you actually need to estimate gaze from EOG? Exhaustive + greedy electrode selection on a 16-channel dataset shows the accuracy elbow sits at 2–3 electrodes — ~81% fewer sensors for a small accuracy cost. ExtraTrees/RandomForest vs. a 1-D CNN.

*Also on the bench:* [drone-flight-blackbox](https://github.com/Rish-736/drone-flight-blackbox) (ESP32 crash-data logger) · [Maze-Solver-Robot](https://github.com/Rish-736/Maze-Solver-Robot) (micromouse, flood-fill + PID)

---

### A few highlights

- **3rd place, Equinox '26** — built HAWK-I, an autonomous drone (S500 frame, Pixhawk 6X, Jetson Orin Nano).
- **Vice-Captain, Team Ardra** — leading the cross-domain build toward ISDC 2027 and bringing new recruits up to speed.
- Member of RoboVITics (Design), IEEE Circuits & Systems Society, and Toastmasters VIT.

---

<div align="center">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&pause=1400&color=8B949E&center=true&vCenter=true&width=480&lines=Always%20up%20for%20a%20good%20hardware%20problem.;Let's%20build%20something%20that%20has%20to%20work." alt="sign-off" />
</div>
