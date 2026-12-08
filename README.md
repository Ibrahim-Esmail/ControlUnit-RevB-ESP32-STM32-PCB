# Control-Unit-RevB-PCB---ESP32-STM32-
**Developed a 4-layer PCB with dual-MCU architecture, assigning motion control and sensor feedback to the ESP32 and actuator control to the STM32F103, with SPI communication between both microcontrollers.**

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/f41023d9-b594-41f5-a9b5-362a582de95b"width="450" >
      <br>
      <strong>Figure 1: Render</strong>
      <br>
   </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/96333499-6859-4701-bf46-2bccbd225422" width="400" >
      <br>
      <strong>Figure 2: Real Life</strong>
      <br>  
   </td>
  </tr>
</table>





## 📑 Table of Contents
 
1. [Overview](#-overview)
2. [My Role & Contribution](#-my-role--contribution)
3. [Key Features & Specifications](#-key-features--specifications)
6. [Schematic Design](#-schematic-design)
7. [PCB Layout](#-pcb-layout)
8. [Bill of Materials](#-bill-of-materials-bom)
9. [Manufacturing](#-manufacturing)
10. [Assembly & Bring-Up](#-assembly--bring-up)
11. [Testing & Results](#-testing--results)
12. [Challenges & Lessons Learned](#-challenges--lessons-learned)
13. [Skills Demonstrated](#-skills-demonstrated)
14. [Repository Structure](#-repository-structure)
15. [How to Reproduce](#-how-to-reproduce)
16. [Future Improvements](#-future-improvements)
17. [Contact](#-contact)



## 📌 Overview
### Control Unit – Revision B
The Control Unit Rev-B is designed for an underwater Remotely Operated Vehicle (ROV), with the ESP32 handling motion control and sensor feedback, while the STM32 manages actuators, including motors and solenoids. **Compared with Rev-A**, whose ESP32-S3-based implementation was limited to 8 simultaneous PWM signals, Rev. B introduces a dual-MCU architecture that expands PWM resources and improves functional isolation and system scalability. It also introduces the lower-cost STM32 as an alternative to the ESP32 for dedicated actuator-control tasks that do not require its higher processing capabilities, and replaces the load switch with a power multiplexer IC.

**Project at a glance**
 
| Item | Details |
|------|---------|
| **Project type** | University Technical Team project |
| **Duration** | 2 weeks (May 2026)  |
| **Board size** | 80 mm × 80 mm |
| **Layers** | 4 (Signal / GND / Power/ Signal) |
| **EDA tool** | Altium Designer  |
| **Fabrication** | NextPCB  |
| **Status** | ✅ Designed · ✅ Assembled · ✅ Tested |


## 👤 My Role & Contribution

- Component Selection 
- Symbol and Footprint Creation
- Captured Schematic
- Did PCB layout, routing and design-rule check (DRC)
- Generated the gerber files (fabrication files)
- Hand-soldered / using soldering iron and hot air soldering staion
- Debugged and validated the hardware
- Wrote the firmware / simple test code using Arduino IDE for ESP32 & STM32


## ✨ Key Features & Specifications

 
| Parameter | Value |
|-----------|-------|
| **Microcontrollers** | ESP32-WROOM-32E-N16 & STM32F103C8T6 |
| **Input voltage** | 5 V |
| **Operating voltage** |  3.3 V (dedicated 3.3V LDO for ESP32 & another 3.3V LDO for STM32) |
| **Interfaces** | UART, SPI, I²C, USB |
| **Connectors** | USB-C, JST-XH, KF, pin headers |
| **Protection** | ESD, Fuse, Power Mux, GPIO Buffer |


## 📐 Schematic Design

<p align="center">
  <img src="https://github.com/user-attachments/assets/52baae79-498b-47c7-9441-d1b5779be8f2"width="80%"/>
</p>
<p align="center"><b>Figure 3: Schematic Block Digram </b></p>

## 🛠️ PCB Layout & Design Decisions

<p align="center">
  <img src="https://github.com/user-attachments/assets/cf549d05-83e4-41bd-b07c-c41765ef7463" width="80%"/>
</p>
<p align="center"><b>Figure 4: Top Layer  </b></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/100ea5da-7969-439f-994b-8adc640d60f4"width="80%"/>
</p>
<p align="center"><b>Figure 5: Layer 2 ( GND Plane )  </b></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7e553ca5-178e-44f1-bfdb-2ee23dd32493"width="80%"/>
</p>
<p align="center"><b>Figure 6: Layer 3 ( Power Polygons )  </b></p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/7723daad-2340-46e3-b4b8-96a0a6559f38"width="80%"/>
</p>
<p align="center"><b>Figure 7: Bottom Layer </b></p>

**🎨 Every power net has its own color in the PCB layout to keep signal integrity, grouping and review easy.**







