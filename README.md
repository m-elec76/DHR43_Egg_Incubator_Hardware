# 🐣 Incubator Controller – STM32G030 + SHT40

> **Industrial-grade temperature, humidity, egg-turning, and emergency ventilation controller for egg incubators.**

This project is a complete hardware and firmware solution for commercial and semi-industrial egg incubators. The controller is built around the **STM32G030C8T6** microcontroller and the **SHT40** digital sensor, and is engineered to support both **relay-based** (simple, robust) and **triac-based** (precise PID) heating modes on the same PCB. The design prioritizes **safety, noise immunity, and field serviceability**, making it suitable for real-world deployment.

### 👥 Roles and Collaboration

| Section | Responsibility |
|---|---|
| **Hardware Design** (Schematic, PCB layout, Component selection, BOM, Documentation) | **Mohammad Ali Abbasi** |
| **Firmware Development** (MCU code) | **Mohammad Reza Zourmand** |

> 🔗 **Firmware Repository**: [DHR43_Egg_Incubator_Software](https://github.com/mzurmand/DHR43_Egg_Incubator_Software.git)

---

## 📋 Part 1: Overview and Features

### ✨ Key Features

| Feature | Description |
|---|---|
| **Dual-Mode Heating Control** | Selectable relay mode (simple, robust) or triac mode (precise PID) on the same PCB — configuration via jumpers only |
| **Temperature & Humidity Sensing** | High-accuracy SHT40 sensor (±0.2°C, ±1.8%RH) connected via a detachable RJ11 socket |
| **Egg Turning Control** | Dedicated relay output for the egg-turning motor |
| **Emergency Ventilation** | Dedicated 220V AC output for the emergency fan, plus an independent 12V DC output via a 2-pin telecom socket |
| **Two-Stage Power Supply** | 12V → 5V (AMS1117) → 3.3V (LD1117) for thermal reduction and noise isolation |
| **Industrial Output Terminals** | Phoenix-style terminal blocks for all 220V AC outputs (temperature, humidity, turning, fan) |
| **Field Programming** | 5-pin SWD header for in-circuit programming and debugging |
| **Single-Layer PCB** | Cost-optimized single-layer design with top-layer jumper traces documented for assembly |

### 🖼️ Project Gallery

| Board top | Board bottom |
| :---: | :---: |
| ![Board top](Docs/board-top.jpg) | ![Board bottom](Docs/board-bottom.jpg) |


### 🧩 System Block Diagram

```mermaid
flowchart TB
    subgraph Power["🔌 Two-Stage Power Supply"]
        DC12["DC 12V Input<br/>(DC Jack)"] --> AMS["AMS1117<br/>→ 5V"]
        AMS --> LCD["LCD Power"]
        AMS --> LD["LD1117<br/>→ 3.3V"]
        LD --> MCU["MCU & ICs Power"]
    end

    subgraph Core["🧠 Control Core"]
        MCU["STM32G030C8T6"]
        SWD["SWD 5-Pin<br/>Header"]
        SWD -.-> MCU
    end

    subgraph Sensors["🌡️ Sensors"]
        SHT40["SHT40<br/>(Temp & Humidity)"]
        RJ11["RJ11 Socket"]
        RJ11 --> SHT40
        SHT40 --> MCU
    end

    subgraph Outputs["⚙️ Outputs"]
        ULN["ULN2003<br/>Relay Driver"]
        RELAY["12V Relays<br/>Millon Base"]
        TRIAC["Triac<br/>(PID Mode)"]
        FAN220["Emergency Fan<br/>220V AC"]
        FAN12["Emergency Fan<br/>12V DC / 2-Pin"]
        
        MCU --> ULN
        ULN --> RELAY
        MCU --> TRIAC
        MCU --> FAN220
        MCU --> FAN12
    end

    subgraph UI["🖥️ User Interface"]
        LCD["LCD<br/>(Ribbon Cable)"]
        MCU --> LCD
    end

    RELAY --> OUT220["220V Outputs<br/>(Phoenix Terminals)"]
    TRIAC --> OUT220
    FAN220 --> OUT220
```
  ### 📐 Enclosure and Physical Dimensions

The controller is housed in a standard industrial panel-mount enclosure (Model 9672, Black ABS).

| Parameter | Specification |
|---|---|
| **Model** | 9672 Black (Standard 96×96 mm Panel-Mount) |
| **External Dimensions** | 82 × 96 × 96 mm |
| **Mounting Hole Spacing** | 61 × 61 mm |
| **Material** | ABS Plastic (High corrosion resistance) |
| **Included Accessories** | Body, Front Panel, Rear Panel, Mounting Clips, Screws |
| **Front Panel Cutouts** | Custom CNC/laser cutouts for 2×16 LCD and 4 control buttons |

> **Note:** The front panel is custom-cut for the 2×16 LCD, 4 LEDs, and 3 push buttons, while the rear panel is cut for a 10-pin Phoenix terminal block, a DC jack, and a 2-pin telecom socket.
---
### 📄 License

This project is licensed under the **Apache License 2.0**. 
See the [LICENSE](LICENSE) file for the full license text.

## 🙏 Credits

- **Hardware Design:** Mohammad Ali Abbasi — [LinkedIn](https://www.linkedin.com/in/mohammadali-abbasi) · Email: [m.elec76a@gmail.com](mailto:m.elec76a@gmail.com) —schematic, PCB layout, component selection, BOM, and documentation
- **Firmware Development:** Mohammad Reza Zourmand  — [LinkedIn](https://www.linkedin.com/in/mzourmand) · Email: [mzselec@gmail.com](mailto:mzselec@gmail.com) — MCU code and control logic

Special thanks to the open-source community for making this project possible.

Copyright © 2026 Mohammad Ali Abbasi and Mohammad Reza Zourmand.