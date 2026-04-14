# STM32 RS485 Communication Board with Power Management

## Overview

This project is a custom-designed embedded PCB based on the STM32 microcontroller. It integrates a multi-stage power system and an RS485 communication interface, designed using KiCad.

The board supports dual power inputs (USB and external supply), includes proper protection mechanisms, and follows good PCB design practices such as grounding, decoupling, and signal integrity.

---

## Features

* STM32 microcontroller (LQFP-48)
* RS485 communication using MAX485
* USB Type-C power input
* External input with protection
* Buck converter for 5V generation
* AMS1117 LDO for 3.3V supply
* UART interface for debugging
* SWD programming interface
* I2C interface support
* On-board push button and LED
* TVS protection for communication lines

---

## Power Architecture

* External input → Buck converter → 5V
* USB input → 5V
* Diode OR-ing for power selection
* 5V → AMS1117 → 3.3V
* Decoupling capacitors for stability

---

## Communication Interfaces

* RS485 (MAX485)
* UART (debug header)
* I2C interface

---

## PCB Design Details

* Designed using KiCad
* 2-layer PCB
* Bottom layer used as ground plane
* Proper decoupling near MCU power pins
* Crystal oscillator placed close to MCU
* RS485 termination resistor included
* Ground stitching vias used

---

## Repository Structure

```
stm32-rs485-power-board/
│
├── docs/
│   ├── pcb_layout.png
│   ├── pcb_Sensor_interface_board.jpg
│   └── schematic.png
│
├── Fabrication/
│   └── Gerber and drill files.zip
│
├── KiCad Project/
│   ├── Sensor_interface_board.kicad_pcb
│   ├── Sensor_interface_board.kicad_prl
│   ├── Sensor_interface_board.kicad_pro
│   └── Sensor_interface_board.kicad_sch
│
└── README.md
```

---

## How to Use

1. Open the KiCad project files from the "KiCad Project" folder
2. Review schematic and PCB layout
3. Use files in "Fabrication" for PCB manufacturing
4. Assemble components and program using SWD

---

## Preview

### PCB Layout
![PCB Layout](docs/pcb_layout.png)

### 3D View
![3D View](docs/pcb_Sensor_interface_board.jpg)

### Schematic
![Schematic](docs/schematic.png)

---

## Tools Used

* KiCad (Schematic and PCB Design)

---

## Author

Tejasswat Rajindu

---

## Version

v1.0

---

## Notes

This project is intended for educational and prototyping purposes. Proper validation is recommended before real-world deployment.
