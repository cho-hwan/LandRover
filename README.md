# LandRover (Based on NASA Open Source Rover)

Welcome to the **LandRover** repository. This project is built upon the **NASA JPL Open Source Rover (OSR)** design, adapted for ground-based navigation and hardware-software interface research.

---

## 🚀 Project Overview

LandRover leverages the proven mechanical architecture of Mars rovers to explore terrestrial environments. The project focuses on integrating robust power management with real-time motor control systems.

* **Base Design**: NASA JPL Open Source Rover (OSR)
* **Software Stack**: Powered by [NASA OSR Rover Code](https://github.com/nasa-jpl/osr-rover-code)
* **Locomotion**: 6-wheel independent drive with a Rocker-Bogie suspension system.

---

## 🛠 Hardware Configuration

### 1. Main Control Board & Power System
The core PCB manages power distribution and high-level communication.

| Component | Function |
| :--- | :--- |
| **INA260 Daughter board** | Monitors real-time voltage and current via I2C query. |
| **3x Roboclaw Stack** | Handles motor driving through serial bus communication. |
| **PCA9685 Daughter board** | Generates PWM signals for precise servo motor steering. |
| **Bus Regulators** | Dedicated 5V (motor power) and 12V bus regulators for system stability. |

<p align="center">
  <img src="figure/PCB1.jpg" width="80%" alt="PCB Front Detail">
</p>

### 2. Connectivity & Interface
The top-side interface facilitates easy connection to the main processing unit (e.g., Jetson Nano or Raspberry Pi).

| Interface | Description |
| :--- | :--- |
| **Motor & Servo Headers** | Support for 6x drive motor headers and 4x steering servo headers. |
| **Safety & Power** | Includes a dedicated fuse holder and power headers for secure battery integration. |
| **Status Indicators** | Features an LED array (U5) for visual system diagnostics. |

<p align="center">
  <img src="figure/PCB2.png" width="80%" alt="PCB Header Interface">
</p>

---

## 🏎 Mobility Demonstration

### Software & Control Logic
The LandRover operates using the NASA OSR software stack, which translates coordinate-based movement commands into individual wheel speeds and steering angles.

* **Kinematics**: Uses Ackermann steering geometry to ensure all wheels follow a common center point during turns, reducing tire scrub.
* **Communication**: The software communicates with the Roboclaw motor controllers over a serial bus using a packet-based protocol.
* **Control Input**: Support for gamepads (PS4/Xbox) and autonomous navigation through ROS-based nodes.

### Performance Test
Testing the steering alignment and basic mobility in an indoor environment.

<p align="center">
  <img src="figure/move.gif" width="60%" alt="Rover Mobility Test" />
</p>

---

## 📸 Media

### Rover Assembly
The structure is designed with aluminum profiles and specialized components to ensure a lightweight yet rigid chassis, optimized for high-performance mobility.

<p align="center">
  <img src="figure/figure1.jpg" width="45%" alt="Rover Front View" />
  <img src="figure/figure2.jpg" width="45%" alt="Rover Top View" />
</p>

---

## 💻 Software
This project utilizes the official codebase provided by NASA JPL. For detailed installation and configuration instructions, please visit the official repository.

* **Official Repository**: [nasa-jpl/osr-rover-code](https://github.com/nasa-jpl/osr-rover-code)

---

## 📄 License
This project follows the NASA JPL Open Source Rover guidelines. All software and hardware designs are subject to the original licenses provided by the creators.