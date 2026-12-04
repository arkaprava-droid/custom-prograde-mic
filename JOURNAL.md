---
title: "Custom USB Studio Microphone"
github: "https://github.com/arkaprava-droid/custom-prograde-mic"
description: "A custom USB microphone built around an 16mm Large Diaphragm."
created_at: "2026-12-03"
total_time: "4h 42m"
---

# December 3, 2026: Planning board size according to encloure
<!-- fabricate:entry 4493 -->

## Journal Entry: PCB Dimension Planning


## Overview
During this session, I focused on mapping out the maximum allowable dimensions for the printed circuit board (PCB) to ensure a proper fit inside the target enclosure, and compared those maximum limits against my current pcb.

## Key Actions Taken
* **Enclosure Analysis:** Evaluated internal physical constraints, mounting points, and clearance boundaries.
* **Size Comparison:** Measured the maximum possible PCB dimensions that can physically fit and cross-referenced them with my current pcb.

![](https://fabricate.hackclub-assets.com/58dce6bcb05b9e30e84de949f5e0a6627ceb0051ef874dacbb149ee6d0b51397/image-jpeg/WhatsApp%20Image%202026-12-03%20at%202.59.55%20PM.jpeg)

**Total time spent: 36m**

# December 3, 2026 (entry 2): Component Selection
<!-- fabricate:entry 4512 -->

**Session Date:** December 3, 2026
**Time Log:** 2:48 PM – 4:15 PM  
**Main Focus:** Main components

---

## Session Overview
I wanted to target **24bit and 48kHz** audio performance.
After reviewing single-chip options and my existing hardware setup, I decided to go with a **Modular Two-Chip Design (MCU + High-Performance Codec)**.

---

## Selected Components

1. **Analog-to-Digital Converter (ADC):** Texas Instruments **PCM1808**
   * *Purpose:* Handles crystal-clear 24-bit audio conversion from the microphone's analog front-end.
2. **USB Audio Bridge / Controller:** **STM32F4 series** (e.g., STM32F411)
   * *Purpose:* Processes the I²S digital stream from the ADC and manages USB Audio Class streaming straight to the computer.
3. **Power Regulation:** **AP2112K-3.3** LDO Regulator
   * *Purpose:* Steps down 5V USB VBUS power into a clean 3.3V rail with high PSRR to eliminate digital noise.
4. **Interface & Protection:** 
   * **USB-B female receptacle** as input
   * **USBLC6-2SC6** ESD protection diode array for safety against static discharge.
5. **Analog Front-End:** Low-noise operational amplifier (such as the **OPA1652**) to buffer the signal from a **16mm condenser/electret capsule**.

---

![](https://fabricate.hackclub-assets.com/66c2d3316d90a753f400de2544f288d48c63d02b5ad1ec6ccb52e0f1f04c5326/image-jpeg/WhatsApp%20Image%202026-12-03%20at%202.59.53%20PM.jpeg)

**Total time spent: 1h 30m**

# December 4, 2026: Designing the USB Power & Analog Regulation Stage
<!-- fabricate:entry 4634 -->

## Journal Entry: Designing the Clean Analog Power Stage
**Date:** December 4, 2026  
**Focus:** Footprint Setup, and Schematic Design (USB Power, ESD Protection, & 3.3V LDO)

---

### Overview
Today I started building the schematic for my project. Because audio circuits are notoriously sensitive to power supply ripple and high-frequency digital noise from USB hosts, I decided to work on the **Power Section** first. My goal was to take raw 5V USB power, protect the board from static discharge, filter out switching noise, and step it down to a clean `3.3V_ANALOG` rail.

---

### 1. Part Selection & Hand-Solderability Setup
Before wiring anything up, I spent time selecting footprints and symbols that balance audio performance with **hand-solderability**. Since I will be assembling this board myself, I deliberately avoided leadless QFN chips:
* **ICs (`STM32F401` , `OPA1652` & `PCM1808`):** While looking up MCUs ,op-amps and ADCs, I verified package variants to make sure I chose parts with exposed gull-wing pin from verified distributors.

---

### 2. USB Input & ESD Protection (`J1` & `U5`)
I started the circuit with a 4-pin USB-B interface (`J1`) feeding directly into a **USBLC6-2SC6** (`U5`) ESD protection array.

* **Why ESD First?** I placed `U5` immediately after the USB connector—*before* any bulk capacitors—so that high-voltage static spikes from plugging in a cable get clamped straight to `GND` rather than degrading my ceramic capacitors or damaging downstream audio chips.
* **Debugging & Catching Mistakes:** While wiring the pass-through data lines on `U5`, I initially mislabeled **Pin 6** as `D+`. Checking the internal schematic symbol saved me from a major headache: Pins 1 & 6 are internally shorted for `D-`, and Pins 3 & 4 are shorted for `D+`. I corrected Pin 6 to `D-` so the differential pairs wouldn't short together.
* **Bulk Decoupling (`C1`):** Right after Pin 5 (`VBUS`) of the ESD chip, I placed a **10µF non-polarized ceramic capacitor** (`C1`) to smooth out voltage dips during hot-plugging. I opted for an X5R/X7R ceramic rated for 16V/25V to avoid DC bias derating and eliminate reverse-polarity mistakes during assembly.

---

### 3. Power Rail Isolation & Voltage Regulation (`FB1` & `U4`)
Raw USB `VBUS` carries high-frequency noise from the host computer. To keep that noise out of the microphone's analog stage:
1. **Ferrite Bead Filtering (`FB1`):** I placed a **`600Ω @ 100MHz` ferrite bead** in series after `C1` to split raw `VBUS` into a dedicated **`A_VBUS`** (Analog VBUS) net.
2. **3.3V LDO Regulator (`AP2112K-3.3`):** I fed `A_VBUS` into an **AP2112K-3.3** (`U4`). I chose this regulator because of its low dropout voltage, high ripple rejection, and easy-to-solder `0.95 mm` pin pitch.
3. **Stability & Output Filtering:** I tied `EN` (Pin 3) directly to `VIN` (Pin 1) so the rail powers up automatically on USB connection, added a **1µF input capacitor (`C2`)** right at `VIN`, and placed a **10µF output capacitor (`C3`)** on Pin 5 (`VOUT`) to establish a rock-solid **`3.3V_ANALOG`** rail.

---

### Datasheets
- https://www.diodes.com/assets/Datasheets/AP2112.pdf
- https://media.digikey.com/pdf/Data%20Sheets/UTD%20Semi%20PDFs/USBLC6-2SC6.pdf

---

### Current Schematic Status
![](https://fabricate.hackclub-assets.com/895ced0bf572859b2f97871450783192b1a8c0c843a4971e3657f5248b144522/image-png/Screenshot%20%283786%29.png)

---

**Total time spent: 2h 36m**
