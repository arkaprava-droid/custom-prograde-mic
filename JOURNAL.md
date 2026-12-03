---
title: "Custom USB Studio Microphone"
github: "https://github.com/arkaprava-droid/custom-prograde-mic"
description: "A custom USB microphone built around an 16mm Large Diaphragm."
created_at: "2026-12-03"
total_time: "2h 6m"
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
