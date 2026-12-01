<div align="center">

# RENTECH Universal ATtiny Dev Board

### Small footprint. Big possibilities.

![Hardware](https://img.shields.io/badge/Hardware-v1.0_REV--A-087F73?style=flat-square)
![MCU](https://img.shields.io/badge/MCU-ATtiny_1614%20%7C%201624%20%7C%203224-176B55?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-40_%C3%97_40_mm-334155?style=flat-square)
![KiCad](https://img.shields.io/badge/Designed_in-KiCad-314CB0?style=flat-square)

<img src="assets/board-overview.png" alt="Three real RENTECH ATtiny boards: bare PCB, assembled prototype, and rear side" width="900">

**One board. Three regulator options. Your next embedded project.**

[PCBWay project](https://www.pcbway.com/project/shareproject/%5BUKRAINE%5D_RENTECH_Universal_ATtiny_SOC_14_Development_Board_42c4ef62.html) · [Hardware files](#hardware-files) · [Assembly guide](#assembly-guide) · [![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-blue.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

</div>

---

## Overview
**Слава Україні!**

Вітаю, козаки та козакині!

За традицією, коротеньке прев'ю українською перед "ентерпрайз" описом. 

Як всігда буває, в якийсь момент мені остогидло гратись з дротами та гризти макетку
зубами для своїх проєктів, тому ми вирішили створити універсальний дев-стенд для сімейства "малюків" AtTiny 1614/24/3224 і інших підходящих за розпіновкою SOIC-14 мікроконтролерів.

Відповідно, було прийнято рішення додати найбільш розповсюджені (у мене в хламиднику) стабілізатори напруги, для того, аби підставляти на плату необхідний в конкретній самодєлці.
Також додали розширення стандартних 14 пінів до 28, аби не гратись з пайкою дротів до дюпонів на льоту.

Сподіваюсь, вам буде корисно. Якщо так, черканіть комент на PCBWay або дайте знати в особисті туй.

Enjoy!

**Note: You can support and vote for us on the PCBWay page:**
[UKRAINE RENTECH UNIVERSAL ATTINY SOIC-14 DEV BOARD](https://www.pcbway.com/project/shareproject/[UKRAINE]_RENTECH_Universal_ATtiny_SOC_14_Development_Board_42c4ef62.html)

The RENTECH Universal ATtiny Dev Board — affectionately known as **Malyuk (Малюк)** — is a compact, reusable hardware platform for prototyping and developing embedded systems around Microchip's modern ATtiny microcontrollers.

It was designed to eliminate the need to build a new controller PCB for every experiment. Select the MCU, choose the appropriate power supply configuration, populate only the necessary components, and connect your peripherals.

The board can be used on a development bench or integrated directly into a finished device.

## Key features

| Feature | Specification |
| :--- | :--- |
| Microcontrollers | ATtiny1614, ATtiny1624, ATtiny3224 |
| MCU package | SOIC-14 |
| PCB | 40 × 40 mm, two copper layers |
| Expansion | 4 × 7 header positions, 2.54 mm pitch; duplicated MCU pin connections |
| Programming | Dedicated 3-pin UPDI header |
| Power | Optional onboard LDO or external regulated supply via selection jumper |
| LDO footprints | SOT-89, SOT-23, SOT-223 |
| Power control | Mechanical latching switch footprint |
| Indication | Power LED with 1 kΩ series resistor |
| MCU decoupling | C1 — 100 nF |
| Mounting | Two 2.2 mm holes for M2 hardware |

The 28 expansion positions are duplicated connections to the 14 MCU pins, not 28 independent GPIOs.

## Assembly guide

<div align="center">
  <img src="assets/ldo-assembly-guide.png" alt="Color-coded v1.0 REV-A regulator selection and capacitor placement guide" width="900">
</div>

### Choose your voltage regulator

| Regulator | Package | Input capacitor | Output capacitor |
| :--- | :--- | :--- | :--- |
| 🟨 U2 — MCP1703Ax | SOT-89 | C2 — 10 µF | C3 — 10 µF |
| 🟦 U3 — MCP1700x | SOT-23 | C4 — 10 µF | C5 — 10 µF |
| 🩷 U4 — AMS1117-3.3 | SOT-223 | C6 — 10 µF | C7 — 22 µF |

**Install only one voltage regulator.** The three LDO footprints share the same input and output rails. The table identifies the intended capacitor pair for each option, not separate power circuits.

Check the exact regulator's pinout, input-voltage limits, dropout, thermal limits, output capacitor type and ESR requirements before assembly. The listed capacitances are the board's design values, not a guarantee of compatibility with every regulator variant.

### Power configuration

- **Onboard regulation:** use the selected LDO and set the power-selection jumper to its regulated output.
- **External regulated power:** bypass the onboard LDO using the power-selection jumper and supply the appropriate regulated voltage.
- Fit C1 (100 nF) for MCU supply decoupling and verify the voltage on V_SYS before powering the MCU or connecting a programmer.

Do not bridge the regulated output and the external power path together. Ensure the MCU, programmer and attached peripherals are compatible with the selected supply voltage.

> The PCB is optimized for the listed ATtiny devices. Other SOIC-14 ICs are not automatically compatible with its fixed power and programming connections.

## Typical applications

- Sensor and display integration
- I²C, SPI and UART experiments
- Battery-powered electronics
- Embedded firmware development and debugging
- Custom electronic instruments and control systems
- Educational projects and reusable development fixtures

## Hardware files

| Revision | Description | Source | Fabrication |
| :--- | :--- | :--- | :--- |
| **v1.0 REV-A** | Original PCB and photographed assembly | [KiCad files](UNIVERSAL%20AtTINY%20STAND%20BOARD/) | [Gerber & drill files](UNIVERSAL%20AtTINY%20STAND%20BOARD/Fabrication%20Output/) |
| **v1.1** | Updated revision; C7 uses an SMD 3528 footprint | [KiCad files](https://github.com/vitaliyrenkas-rgb/RENTECH-UNIVERSAL-AtTINY1614-PROJECT-BOARD/tree/v.1.1/UNIVERSAL%20AtTINY%20STAND%20BOARD) | [Gerber & drill files](https://github.com/vitaliyrenkas-rgb/RENTECH-UNIVERSAL-AtTINY1614-PROJECT-BOARD/tree/v.1.1/UNIVERSAL%20AtTINY%20STAND%20BOARD/Fabrication%20Output) |

The photographs and color-coded assembly guide show **v1.0 REV-A**. Always use the schematic, PCB and fabrication files from the same revision. Physical validation of every MCU/regulator combination is not claimed.

The KiCad project includes the schematic, PCB layout, manufacturing outputs and a custom mechanical-switch footprint. Use the source files for modifications and the fabrication outputs for PCB manufacturing.

## License
## License

Copyright © 2026 Vitaliy Renkas / RENTECH.

The original hardware design and documentation are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

Commercial use of the licensed design requires separate permission from the copyright holder.

For commercial licensing and partnership inquiries, please contact RENTECH.

**Free for makers. Licensed for business.**

---

<div align="center">

**RENTECH**

*Designed with purpose. Built with passion.*

**Proudly designed and manufactured in Ukraine under fire. 🇺🇦**

</div>
