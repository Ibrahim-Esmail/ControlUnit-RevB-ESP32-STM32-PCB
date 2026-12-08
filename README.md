# Control-Unit-RevB-PCB---ESP32-STM32-
**Developed a 4-layer PCB with dual-MCU architecture, assigning motion control and sensor feedback to the ESP32 and actuator control to the STM32, with SPI communication between both microcontrollers.**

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
The Control Unit Board contains the microcontroller (ESP32), which is responsible for controlling the motion of the ROV by sending signals to the Electronic Speed Controller (ESC) and receiving feedback from various sensors, including the IMU, magnetometer, temperature, pressure, and  leakage sensors.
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
