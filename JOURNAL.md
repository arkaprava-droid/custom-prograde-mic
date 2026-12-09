---
title: "Prograde Microphone"
github: "https://github.com/arkaprava-droid/custom-prograde-mic"
description: "A custom USB microphone PCB built around an 16mm Large Diaphragm."
created_at: "2026-12-03"
total_time: "31h 18m"
---

# December 3, 2026: Planning board size according to encloure

# Journal Entry: PCB Dimension Planning

**Time Spent:** 0.6 hours (2:15 PM – 2:48 PM)

## Overview
During this session, I focused on mapping out the maximum allowable dimensions for the printed circuit board (PCB) to ensure a proper fit inside the target enclosure, and compared those maximum limits against my current pcb.

## Key Actions Taken
* **Enclosure Analysis:** Evaluated internal physical constraints, mounting points, and clearance boundaries.
* **Size Comparison:** Measured the maximum possible PCB dimensions that can physically fit and cross-referenced them with my current pcb.

![](https://fabricate.hackclub-assets.com/58dce6bcb05b9e30e84de949f5e0a6627ceb0051ef874dacbb149ee6d0b51397/image-jpeg/WhatsApp%20Image%202026-12-03%20at%202.59.55%20PM.jpeg)

**Total time spent: 36m**

# December 3, 2026: Component Selection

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

**Date:** December 4, 2026  
**Time Spent:** ~2.5 hours.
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

# December 5, 2026: STM32F401RBT6 and Audio Bridge

**Date:** December 5, 2026

**Time Spent:** 3 hours (12:00 AM – 3:00 AM)

**Focus:** Microcontroller Selection, Datasheet Verification, Split Power Domains, USB/SWD Routing, & High-Speed Clocking (`U1`)

---

### Overview

After finishing the analog power stage earlier, I spent a late-night session designing the **Microcontroller & USB Interface** (`U1`). Since my project uses a modular two-chip architecture to keep noisy digital logic isolated from the sensitive audio converter, the STM32's job is to receive 24-bit digital audio over I²S from the `PCM1808` ADC and stream it to the host computer via USB Audio Class (UAC). Reading through the `STM32F401RBT6` and `USBLC6-2SC6` datasheets closely during this session saved me from several critical hardware bugs before moving to PCB layout.

### 1. Choosing the `STM32F401RBT6` (`LQFP-64`)

Initially, I looked at the `UFQFPN-48` (`STM32F401CRUx`) package, but after comparing package drawings in the datasheet, I switched to the **`STM32F401RBTx` in an `LQFP-64` package** before wiring the schematic:

* **Hand-Solderability & Probing:** Unlike the leadless QFN package—which hides pads underneath and requires hot air or a reflow oven—the `LQFP-64` has exposed gull-wing leads around all four sides. This makes it much easier to hand-solder, inspect visually, and probe with a multimeter during bring-up.

* **Headroom for Expansion:** Both variants share the same 84 MHz ARM Cortex-M4 core, native USB 2.0 peripheral, and I²S interfaces, but the `LQFP-64` gives me 50 GPIOs instead of 36 so I can easily add a hardware mute button or status LEDs later (*no plans tho*).

### 2. Isolating `3.3V_DIGITAL` from `3.3V_ANALOG`

One of the most important architectural decisions tonight was splitting my 3.3V supply into two domains so the microcontroller's 84 MHz switching transients don't bleed into my microphone recordings:

* **Catching the `VCAP1` Capacitor Mistake via Datasheet:** While reviewing the `STM32F401RBT6` electrical characteristics datasheet, I double-checked the internal core voltage regulator requirements on Pin 30 (`VCAP1`). I had initially placed a `100 nF` capacitor (`C13`) there, which the datasheet warns will cause erratic core resets and instability. I swapped `C13` to the required **`4.7 µF` low-ESR ceramic capacitor** to `GND`.

### 3. Verifying Datasheets & Solving Schematic Routing Issues

Reading the actual pinout diagrams and internal block schematics helped me catch and resolve several wiring issues again:

* **Fixing Misplaced Pin Labels & Floating Wires:** During a careful pin-by-pin audit against the `LQFP-64` pinout table, I caught that `PA11`/`PA12` and `SWDIO`/`SWCLK` had initially been placed on the wrong GPIO pins (`PC10`/`PC11` and `PC13`/`PC14`). I corrected the mappings to **Pin 44 (`PA11`)**, **Pin 45 (`PA12`)**, **Pin 46 (`PA13` / `SWDIO`)**, and **Pin 49 (`PA14` / `SWCLK`)**.

* **Simplified Programming & Reset (`J2`):** Instead of adding physical `BOOT0` buttons that take up PCB space inside a microphone body, I pulled `BOOT0` (Pin 60) permanently low through a `10 kΩ` resistor (`R1`) and wired a 5-pin `SWD` header (`J2` — `3.3V_DIGITAL`, `SWDIO`, `SWCLK`, `GND`, and `NRST` with a `100 nF` filter cap `C14`). This allows direct flashing and live debugging via ST-Link V2.

### 4. Adding the 12 MHz High-Speed External Crystal (`Y1`)

Checking the USB peripheral clock requirements in the datasheet showed that USB 2.0 Full-Speed requires tight ±0.25 clock accuracy, whereas the STM32's internal 16 MHz RC oscillator drifts too much over temperature—which would cause dropped audio packets or USB enumeration failures.

* **Crystal & Load Capacitor Calculation:** I added a **12 MHz quartz crystal (`Y1`)** across `PH0` (`OSC_IN`, Pin 5) and `PH1` (`OSC_OUT`, Pin 6).I selected two **`12 pF` load capacitors (`C15`, `C16`)**.

* **Audio Clock Synergy:** Beyond keeping USB packets drop-free, a 12 MHz crystal allows the STM32's internal audio PLL to synthesize a clean, low-jitter `12.288 MHz` Master Clock (`MCK`) for the `PCM1808` ADC in the next stage.

---

![](https://fabricate.hackclub-assets.com/734fa024d52a9c64962944cbf142fbd6e29fc7b0fdceed33a3489140fa505f08/image-png/Screenshot%20%283791%29.png)
![](https://fabricate.hackclub-assets.com/ae96d8a611c94e5a677a96aa3fd95cc3a4eda1216986bdd28149d65ff6ce69c4/image-png/Screenshot%20%283792%29.png)

**Total time spent: 3h**

# December 5, 2026: Integrating the PCM1808 Audio ADC with STM32

**Date:** December 5, 2026 (entry 2)

**Time spent:** ~2.5 hours.

---

### Overview

Today's focus was figuring out the digital audio routing between my analog to digital converter, the `PCM1808PWR`, and my `STM32F401RBT6` microcontroller. I spent a couple of hours diving into the TI PCM1808 EVM schematic and the STM32 datasheets to get the hardware configuration right before working on the schematic.

### Figuring out the I²S Interface

The PCM1808 outputs digital audio via I²S, which requires four main data and clock lines: `SCKI` (System Clock), `LRCK` (Word Select), `BCK` (Bit Clock), and `DOUT` (Data Out). I needed to map these to the STM32.

I looked into the STM32's I²S capabilities and found it has two main interfaces available: I2S2 and I2S3\. After comparing them, I realized they are functionally identical for standard audio processing—the only real differences are a negligible variance in power consumption (1.90 µA/MHz vs 1.67 µA/MHz) and their pin mappings (Alternate Function 5 vs Alternate Function 6). I decided I can safely just use whichever one makes the PCB routing cleaner.

### Master vs. Slave Mode: Who drives the clocks?

The biggest architectural decision was figuring out the clocking scheme. Should the ADC or the Microcontroller be the I²S Master?

I decided to configure the **STM32 as the Master** and the **PCM1808 as the Slave**.

* **Why?** The STM32F401RBT6 has a dedicated internal audio PLL (`PLLI2S`) specifically designed to generate precise audio frequencies. By setting the STM32 as the master, it can generate the Master Clock (`MCK`), Word Select, and Bit Clock all in perfect synchronization and feed them directly into the `PCM1808`.
* If I had made the PCM1808 the master, I would have had to add an external crystal oscillator circuit to the board just to provide its system clock. Using the STM32 as the master saves board space, reduces BOM cost, and prevents audio dropouts caused by clock jitter.

### Hardwiring the Hardware Modes

To configure the `PCM1808` to act as a Slave and output standard 24-bit I²S audio, its configuration pins—**`MD0`, `MD1`, and `FMT`**—all need to be driven LOW.

I debated whether to connect these to the STM32's GPIO pins so I could control them via software, or just hardwire them. I ended up looking at the official TI PCM1808 EVM (Evaluation Module) schematic and decided to hardwire them to Ground using **10kΩ pull-down resistors**.

* **Why?** Because my microphone project has a fixed configuration—it will only ever need to operate in Slave mode using the standard 24-bit I²S format. Software flexibility isn't needed here. By hardwiring these pins to ground with 10k resistors, I provide a stable hardware state immune to noise, and more importantly, I free up three GPIO pins on the STM32 that I can now use for user-interface stuff like LEDs or buttons.

### Datasheets

- https://www.ti.com/lit/ug/sbau349/sbau349.pdf
- https://www.st.com/en/microcontrollers-microprocessors/stm32f401rb.html
- https://www.ti.com/lit/ds/symlink/pcm1808.pdf?ts=1796370716161&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FPCM1808%252Fpart-details%252FPCM1808PWR


---

![](https://fabricate.hackclub-assets.com/86dd2e066a066c40ccdbcf4657263e05631c7ff0afd291e0d1f6ce056c9400b9/image-png/Screenshot%20%283793%29.png)

**Total time spent: 2h 30m**

# December 5, 2026: Designing the OPA1652 Preamp Stage

**Date:** December 5, 2026 (entry 3)

**Time spent:** ~3 hours

---

### Overview

This time I focused on designing the analog front-end and preamplifier stage around the **TI `OPA1652AIDGK`** dual operational amplifier. Since my 16 mm electret condenser capsule outputs a weak millivolt-level signal, I needed to design a clean, low-noise amplification and buffering circuit to bring it up to line level before feeding it into my `PCM1808` ADC.

### Power Rail & Supply Voltage Adjustments

While reviewing the `OPA1652AIDGK` datasheet during my first session, I caught a critical hardware constraint: the op-amp requires a minimum single-supply voltage of **4.5V** (operating from 4.5V to 36V).

* **Why this mattered:** Initially, I considered powering the analog stage from my `3.3V_ANALOG` rail, which would have fallen below the chip's minimum operating threshold. Instead, I routed Pin 8 (`V+`) directly to my filtered **`A_VBUS` (5V)** rail—the same clean 5V supply feeding the `PCM1808`'s analog `VCC` pin—and tied Pin 4 (`V−`) to `GND`. This aligns my analog signal chain on a unified 5V supply and maximizes voltage headroom before clipping.

### Biasing the Capsule & Creating a 2.5V Virtual Ground

Because the circuit runs on a single-supply 5V rail with no negative voltage supply, an audio waveform centered at 0V would clip the negative half of the wave. To solve this, I built two separate biasing networks:

1. **Capsule JFET Power (`V_MIC`):** My 16 mm capsule has a built-in JFET impedance converter that needs clean DC power. I filtered `A_VBUS` through a **1 kΩ resistor** and a **47 µF polarized electrolytic capacitor** to strip out high-frequency USB ripple, then fed the capsule's signal pin through a **2.2 kΩ bias resistor**.

2. **Mid-Rail Virtual Ground (`2.5V_BIAS`):** To center the audio waveform safely inside the op-amp's 0V–5V range, I built a voltage divider using two **10 kΩ resistors** in series between `A_VBUS` and `GND` (bypassed with a **10 µF capacitor**). I initially wired them in parallel by mistake, which would have pulled the node straight to 5V, before correcting them into a proper series divider.

* **Why not use the PCM1808's `VREF` pin?** Even though the `PCM1808` has a \~2.5V `VREF` pin, the datasheet notes it is an unbuffered internal reference meant strictly for decoupling capacitors. Loading it with external op-amp bias resistors would degrade the ADC's noise floor, so building an isolated divider keeps the converter clean.

### Gain Configuration & Channel Termination

In the evening session, I finalized the feedback network and unused channel routing:

* **Setting \~21 dB of Gain:** I configured Channel A as a non-inverting amplifier using a **10 kΩ feedback resistor** (`OUTA` to `INA-`) and a **1 kΩ resistor** in series with a **22 µF polarized capacitor** to `GND`. Placing the capacitor in series blocks DC current so the op-amp maintains a unity gain ($1\times$) for DC—keeping the output centered at 2.5V—while amplifying AC audio signals by $1 + \frac{10\text{ k}\Omega}{1\text{ k}\Omega} = 11\times$ (\~21 dB).

* **Terminating Unused Channel B:** Because this is a mono microphone, Channel B on the `OPA1652` was left unused. Rather than leaving its pins floating—which can cause parasitic oscillations, excess current draw, and noise injection—I wired it as a stable unity-gain buffer by tying `INB+` (Pin 5) to `2.5V_BIAS` and shorting `INB-` (Pin 6) directly to `OUTB` (Pin 7).

---

### Wrapping Up the Schematic

With all blocks wired up, I organized the schematic layout from left to right and ran KiCad's **Electrical Rules Checker (ERC)** to catch any hidden connection mistakes before moving to PCB layout:

* **Unused Pin Flags:** I placed `No Connect` flags on all unused `STM32F401RBT6` GPIO pins so ERC wouldn't flag them as unintentional floating inputs.

* **Debugging `PWR_FLAG` & Power Conflicts:** Running ERC initially threw *"Input Power pin not driven by any Output Power pins"* errors on `VBUS`, `A_VBUS`, and `GND` (for `VSSA`), since KiCad doesn't treat passive USB connector pins as active power sources. I initially put `PWR_FLAG` symbols on the LDO outputs too, which caused *"Power output and Power output are connected"* conflicts—removing those from the regulator outputs and placing `PWR_FLAG` strictly on `VBUS`, `A_VBUS`, and `GND` cleared every power error.

* **Footprint Assignments:** ERC also flagged missing footprints on `U2` (`PCM1808`) and `U3` (`OPA1652`). I assigned the footprints to the ADC and chose the **`DGK8-M` (Maximum density)** `DGK8-M` variant too for the op-amp so the slightly longer pads make hand-soldering much easier.

### Datasheets

* https://www.ti.com/lit/ds/symlink/opa1652.pdf

* https://www.ti.com/lit/ds/symlink/pcm1808.pdf

![](https://fabricate.hackclub-assets.com/811e84c16a6eb7d562b5afd7f88b6512008a44b67ba6f0386388d03ea3abb1a1/image-png/Screenshot%20%283800%29.png)
![](https://fabricate.hackclub-assets.com/2b1d69d3367fcc22a9d69dbb7035d579d49d565c64bccd7e445bcd70af13692b/image-png/Screenshot%202026-12-05%20213858.png)
![](https://fabricate.hackclub-assets.com/c9648c446fd8f96272aeb8b640a53a35d46868ecec097bccbc504749148f2a47/image-png/Screenshot%20%283803%29.png)
![](https://fabricate.hackclub-assets.com/5a88b4d7c35bf74de86bca373e2c9de4efd682fe91c46fa42568114cf8a3c85b/image-png/Screenshot%20%283804%29.png)
![](https://fabricate.hackclub-assets.com/fb3f624440a60f5eb0a5832f49d05ec932104333b23a04dc1bd0c958fe21ba44/image-png/Screenshot%20%283798%29.png)
![](https://fabricate.hackclub-assets.com/2cecce79612de4d1a3e619f777b22ae225f098d152152f0abe968fe89cd1fb31/image-png/Screenshot%20%283799%29.png)

**Total time spent: 3h**

# December 6, 2026: Assigning the Footprints

**Date:** December 6, 2026

**Time spent:** ~0.4 hours.

---

### Overview

My morning started with assigning the footprints to all the components in my KiCad schematic before moving into the layout editor. Since I plan to assemble this board myself with a soldering iron rather than using a stencil or hot air station or reflow oven ( i don't have them 🥲), every footprint choice was driven by **hand-solderability**.

### SMD Passives & Polarized Tantalum Capacitors

For all standard resistors, ceramic decoupling capacitors, and the `FB1` ferrite bead (`600Ω @ 100 MHz`), I selected **0805 `HandSolder`** footprints (`R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` and `C_0805_2012Metric_Pad1.18x1.45mm_HandSolder`).

* **Why?** 0805 parts are large enough to grip comfortably with tweezers, and KiCad's `HandSolder` variants extend the copper pads slightly outward so my iron tip can easily heat both the pad and the component lead without causing tombstoning.

For the larger polarized capacitors (`10 µF`, `22 µF`, and `47 µF`), I wanted to keep the board fully surface-mount without dealing with bulky radial cans or tricky aluminum SMD electrolytics. Instead, I assigned **SMD Tantalum `HandSolder`** footprints (`CP_EIA-3528-21_Kemet-B_HandSolder`), which sit flat on wide rectangular pads just like oversized resistors.

### Crystal & Fixed IC Packages

* **12 MHz Crystal (`Y1`):** Rather than a tall through-hole crystal, I went with the 2-pin SMD **`Crystal_SMD_HC49-SD`** footprint. Its gull-wing leads stick out horizontally from the sides of the package, making them easy to solder by hand while keeping a low profile on the board.
(*Earlier I had **`Crystal_SMD_HC49-SD_HandSoldering`** selected, but its solderpads were too big so i switched to **`Crystal_SMD_HC49-SD`.*** ) 

* **Active ICs (`U1`, `U2`, `U3`):** The `STM32F401RBT6` (`LQFP-64_10x10mm_P0.5mm`), `PCM1808PWR` (`PCM1808:DGK8-M`), and `OPA1652AIDGK` (`OPA1652:DGK8-M`) have fixed physical lead pitches (`0.5 mm` and `0.65 mm`), so I assigned their exact standard packages and plan to drag-solder them using flux.

### Connectors & Off-Board Wiring

Different connectors on the board serve very different mechanical roles, so I tailored each footprint accordingly:

* **USB Input (`J1`):** Assigned a 4-pin right-angle shrouded **`JST_XH_S4B-XH-A-1_1x04_P2.50mm_Horizontal`** through-hole header. This lets me connect a pre-wired panel-mount USB-B jack cleanly and prevents accidentally plugging the cable in backwards.

* **ST-Link V2 Programming (`J2`):** Since I will only flash the STM32 firmware once or twice during setup, I didn't want permanent through-hole pins sticking off the board. I assigned an unpopulated SMD footprint (**`PinHeader_1x05_P2.54mm_Vertical_SMD_Pin1Left`**) so I can simply tin the pads and hold Dupont jumper tips against them during flashing.

* **Microphone Capsule Pads (`J3`):** Assigned **`SolderWire-0.5sqmm_1x02_P4.6mm_D0.9mm_OD2.1mm`**. The wide 4.6 mm hole spacing prevents solder bridges between `M+` and `M-`, while the extra unplated strain-relief holes let me loop the capsule wires through the PCB so tugging on them won't rip the copper pads off.

---

![](https://fabricate.hackclub-assets.com/eed50f2649865094a00702d8c039d7f45af72b7d86351a21ca9c26772d862c3e/image-png/Screenshot%20%283808%29.png)

**Total time spent: 24m**

# December 7, 2026: PCB Outline & Footprint Re-assignment

**Date:** December 7, 2026

**Time spent:** ~1.7 hours.

---

### Overview

Few late night work, defining the exact physical board outline on KiCad's `Edge.Cuts` layer so the PCB drops directly into my existing USB microphone housing, fixing two IC footprint mismatches, and configuring a 4-layer PCB stackup to keep the audio signal path clean inside the tight enclosure. Oh, also added 2 mounting holes!

### Shaping the Board Outline & Screw Notches

Using digital caliper measurements of the microphone chassis, I drew a custom **trapezoidal board outline** (`35.9 mm` top width tapering down to `32.9 mm` bottom width over a `45.3 mm` length).

* **Why?** The microphone body tapers slightly toward the base, so a standard rectangular PCB wouldn't slide all the way into the internal mounting rails.

Next, I cut two semi-circular side notches into the tapered edges `21.6 mm` down from the top edge for the housing screws.

* **Why?** Because the screw centers sit right on the outer edges of the trapezoid, full circular drill holes would have broken through the board perimeter. Measuring the screw hardware showed a `3.2 mm` shaft and a `3.9 mm` head—by cutting inward edge notches instead of oversized holes, the screw heads act as a flange to clamp the PCB securely against the chassis.

### Re-assigning Mismatched IC Footprints

When I imported my schematic into the PCB editor, I noticed that two of my main audio ICs had imported with the wrong physical pin counts:

* **`PCM1808PWR` (`U2`):** Imported as an 8-pin package instead of its 14-pin body. I cleared the default library filter and re-assigned it to **`Package_SO:TSSOP-14_4.4x5mm_P0.65mm`**.

* **`OPA1652AIDGK` (`U3`):** Imported as a 4-pin symbol footprint instead of an 8-pin op-amp. I re-assigned it to **`Package_SO:VSSOP-8_3x3mm_P0.65mm`** (MSOP-8).

* **Why?** Both parts had defaulted to generic library footprints with mismatched pin counts, which would have prevented proper routing and made it impossible to solder the actual chips onto the finished board.

### Switching to a 4-Layer PCB Stackup

Finally, I updated the Board Setup in KiCad from 2 copper layers to a **4-layer stackup** (`F.Cu` Signal, `In1.Cu` GND Plane, `In2.Cu` Power Plane, `B.Cu` Signal).

* **Why?** Fitting high-speed digital clocks (USB and I²S) alongside a low-level analog microphone preamp inside a compact `35.9 mm × 45.3 mm` footprint on a 2-layer board would slice up the ground pour and risk digital switching noise bleeding into the audio floor. Moving `GND` and power (`3.3V` / `A_VBUS`) onto dedicated internal planes gives much better noise shielding and frees up both outer layers for cleaner component placement and routing.

---

![](https://fabricate.hackclub-assets.com/7158ab76191361386aa1591fda0b795bd8fda0331c94b393a81f7a7ee3142b0c/image-png/Screenshot%20%283822%29.png)
![](https://fabricate.hackclub-assets.com/7f2660a9bcd11d5766052763c07d70bef97e57ee87ab56e8eba5b34a094737bb/image-png/Screenshot%20%283823%29.png)
![](https://fabricate.hackclub-assets.com/da7586a238df09015652d4d914d8976f703983d515fb6a52e5329a3bd10a855d/image-png/Screenshot%20%283824%29.png)

**Total time spent: 1h 42m**

# December 7, 2026: Layout management

**Date:** December 7, 2026 (entry 3)

**Time spent:** ~4 hours

---

### Overview

Lets work on PCB layout phase for my project, focusing on getting the foundational power and digital blocks placed cleanly before touching the sensitive analog audio section. I finalized the power input layout, swapped out a bulky crystal footprint, and locked in the placement for the `STM32F401RBT6` along with its decoupling capacitors and clock circuit.

### Power Input Section & Switching to an SMD Crystal

I started by organizing the USB and power regulation section (`J1`, `U4`, `U5`, `U6`, and their filter capacitors) along the bottom edge of the board. Keeping the power domain isolated at the bottom gives me a clean separation from the analog audio circuitry that will eventually sit at the top.

While laying out the clock circuit for the STM32, I ran into a physical space issue: the original HC-49 through-hole crystal (`Y1`) was massive and crowded the mounting holes on my compact 35.9 mm × 45.3 mm board. 

* **Why I changed it:** I swapped the schematic symbol to `Crystal_GND23_Small`. Switching to a low-profile SMD package freed up critical board real estate, i wanted to put the crystal and its two `12pF` load capacitors (`C15`, `C16`) right next to the STM32's `PH0`/`PH1` oscillator pins to keep the clock loop short and noise-free but it came with some compromises😭(couldnt achieve what I wanted, will look into it later)

### STM32 Orientation & Decoupling Placement

Next, I focused on placing the `STM32F401RBT6` (`U1`) in the center of the board and surrounding it with its decoupling capacitors.

I debated rotating the STM32 45 degrees into a diamond orientation to give the crystal extra clearance from the left mounting hole (`H1`). However, I decided to **keep the MCU orthogonal (0-degree rotation)**.

* **Why?** Rotating a QFP package 45 degrees increases its X/Y bounding box, which would crowd both mounting holes and force all my USB, power, and I²S traces into awkward diagonal paths. Keeping it square allows traces to run cleanly to their respective board zones while leaving plenty of room to place each `100nF` decoupling capacitor within 1–2 mm of its `VDD`/`VDDA` pin cluster.

---

![](https://fabricate.hackclub-assets.com/d5c9d232f1ca32bcc6498826480b26d57af5802ec632278237a75e7080754e18/image-png/Screenshot%20%283839%29.png)
![](https://fabricate.hackclub-assets.com/aaab4bc7809ddba53726fa1890728726775d27e7d2d4b3630523bf86a63a9540/image-png/Screenshot%202026-12-07%20213510.png)

**Total time spent: 4h**

# December 8, 2026: PCB Editor work

**Date:** December 8, 2026

**Time spent:** ~5 hours

---

### Overview

Today's focus was transitioning from the schematic into the PCB Editor to complete the full initial component placement layout for the project. While the board still needs some fine-tuning before I move on to full trace routing, getting every block positioned strategically sets the foundation for clean signal integrity and easy debugging later on.

### Partitioning Analog and Digital Domains

When laying out a mixed-signal board like this, the biggest challenge is keeping high-speed digital switching noise out of the sensitive analog audio path. To solve this, I physically partitioned the board into distinct zones:

* **Upper Section (Analog & ADC):** I grouped the microphone input stage, op-amp conditioning, and the `PCM1808PWR` ADC together near the top of the board. Keeping these components tightly clustered minimizes the length of sensitive analog traces, reducing the chance of picking up electromagnetic interference (EMI) or parasitic noise.

* **Lower Section (Digital & USB):** I placed the `STM32F401RBT6` microcontroller in the centre and the USB interface toward the bottom. Isolating the digital logic and clock lines away from the analog front-end prevents high-frequency switching noise from coupling into the audio signal before it gets digitized.

### Designing for Practical Debugging (`TP1` & `TP2`)

During placement, I also thought ahead to hardware bring-up and troubleshooting. Instead of cluttering the board with unnecessary test points, I narrowed my ground references down to just two dedicated test points: **`TP1`** and **`TP2`**, both tied directly to the `GND` net.

* **Why?** Having two strategically spaced ground points makes probing rails and signals with a multimeter or oscilloscope significantly easier without stretching ground leads across active traces. I placed `TP1` near the upper analog/ADC section and `TP2` near the lower STM32 section, ensuring both sit in open, accessible spots away from tight component courtyards and mounting holes.

### Next Steps & Layout Tuning

Even though the full component placement is now on the board, a few areas still need fine-tuning before I commit to routing:

1. **Decoupling Capacitor Proximity:** Double-checking that all bypass capacitors sit as close as physically possible to their respective pins

2. **Courtyard & Clearance Checks:** Tweaking tight component spacing around connectors and test points so copper zone fills (`GND` planes) flow cleanly without creating isolated copper islands.

3. **Trace Routing Prep:** Adjusting the orientation of the `STM32` and `PCM1808` slightly if needed to untangle the I²S data and clock ratsnest lines (`SCKI`, `LRCK`, `BCK`, and `DOUT`).

---

![](https://fabricate.hackclub-assets.com/67277e3e59bec86b27e5ba7cab7e3a3de028f96cdd6b86bc9aa17d41ac1b3202/image-png/Screenshot%20%283847%29.png)
![](https://fabricate.hackclub-assets.com/4c93d9b58fc73d1df8530f0d1bf8c015e73e13eae92ed2f4de6504ccf62a11d4/image-png/Screenshot%202026-12-08%20185413.png)

**Total time spent: 5h**

# December 9, 2026: Finished Routing everything

**Date:** December 9, 202 (entry 3)

**Time spent:** ~7 hours.

---

### Overview

Today's focus was routing the entire 4-layer PCB—carefully separating sensitive analog audio paths, high-speed digital/I²S lines, and power distribution—and running the Design Rules Checker (DRC) to catch layout issues before fabrication. Across two work sessions (an evening setup/DRC pass a 5-hour main routing session)

### Setting Up Net Classes and Layer Strategy

Before laying down traces, I organized the board's routing rules and 4-layer stackup (`F.Cu` signal, `In1.Cu` ground plane, `In2.Cu` power plane, and `B.Cu` signal/bottom passives) to prevent digital switching noise from bleeding into the microphone's analog audio path.

* **Net Classes:** I kept the net structure clean with two main classes: `Default` (`0.20 mm` track width, `0.6 mm` via / `0.3 mm` drill) for signal lines, and a dedicated `Power` net class (`0.50 mm` track width) for rails like `VBUS`, `A_VBUS`, `3.3V_ANALOG`, and `3.3V_DIGITAL`.
* **Why?** Giving power traces a wider `0.50 mm` path lowers trace resistance and voltage drop under load, while keeping signal traces at `0.20 mm` (or `0.15 mm` for tight IC pin escapes) allows clean routing around fine-pitch pins on the `STM32F401RBT6` (`U1`) and `PCM1808` (`U2`).

### Routing Analog Audio First

I started routing on the top signal layer (`F.Cu`) with the analog audio chain—from the microphone input (`J3`), through the `OPA1652` op-amp stage (`U3`) and its RC anti-aliasing filter (`C26`, `R3`, `C25`), directly into the `PCM1808`'s `VINL` input.

* **Why?** Sensitive low-level audio signals and reference nodes (`VREF` and `2.5V_BIAS`) are vulnerable to crosstalk from fast digital clocks. By routing the analog section first on the quieter left/upper area of the board, I gave it the shortest, most direct path on `F.Cu` without needing vias, keeping it well away from the STM32's digital pins.
* I also kept `VREF` and `2.5V_BIAS` as short, local `0.20 mm–0.30 mm` traces rather than wide pours, placing their decoupling capacitors right next to the IC pins with immediate ground vias to keep the voltage references stable and low-impedance.

### Digital I²S Signals & Power Plane Zones

Once the analog paths were locked in, I routed the digital I²S lines (`SCKI`, `BCK`, `LRCK`, `DOUT`) through their `47 Ω` series damping resistors (`R4`–`R7`) to the STM32, along with the SWD debug lines and `NRST` (making sure `NRST` hits its `100 nF` filter capacitor `C14` right at STM32 pin 7 before heading to the header `J2`).

For power distribution on the third layer (`In2.Cu`), instead of snaking thin power lines across the board, I poured separate copper zones for `VBUS`, `3.3V_ANALOG`, and `3.3V_DIGITAL` (using a `0.30 mm` minimum width and `0.50 mm` thermal spoke width so KiCad could pour cleanly without thin copper slivers).

* **Why?** Using separate power polygons on `In2.Cu` gives each rail a low-impedance copper sheet while physically isolating noisy digital switching (`3.3V_DIGITAL`) from the analog supply (`3.3V_ANALOG`). Where `3.3V_ANALOG` only needed to reach a single pin on the STM32, I used a direct `0.50 mm` trace rather than creating unnecessary zone clutter.

### Ground Stitching & DRC Troubleshooting

To give every signal a continuous, low-inductance return path, I kept the second layer (`In1.Cu`) as one unified `GND` plane rather than splitting it, and placed `0.6 mm / 0.3 mm` through-hole stitching vias spaced `3 mm` apart along the boundary between the digital and analog sections (plus local `GND` vias right beside every decoupling capacitor).

Running the Design Rules Checker caught a few subtle configuration issues that were quick to diagnose and fix:

1. **Unassigned 2nd Layer (`In1.Cu`) Net:** During an earlier copper pour, I forgot to assign `In1.Cu` to the `GND` net, which caused DRC to flag unconnected `GND` vias (`Via is not connected or connected on only one layer`). Assigning the zone properly to `GND` and refilling (`B`) tied all the return vias into the ground plane.
2. **Board Edge & Silkscreen Violations:** DRC flagged `C26` Pad 1 at `0.34 mm` from `Edge.Cuts` (below the `0.50 mm` minimum), so I nudged `C26` slightly inward. It also flagged silkscreen reference text at `0.70 mm` height against the `0.80 mm` design rule minimum, which I resolved by bulk-editing reference designators to `0.80 mm` height with a `0.12 mm` stroke thickness.
3. **Floating Copper Islands:** On `F.Cu`, the ground pour left behind small disconnected copper pockets (`Isolated copper fill` warnings). Since floating copper can act like an antenna and couple noise, and `In1.Cu` already provides a solid ground plane, I enabled **Remove islands: Always** on the `F.Cu` zone to clean them up.

---

![](https://fabricate.hackclub-assets.com/7277bef9d260ba0a2793edff916dc8c1943a532704aeeaba4e6954b2fb1807b1/image-png/Screenshot%202026-12-09%20162200.png)
![](https://fabricate.hackclub-assets.com/0d762014edf2e18f3a5efe32fc1d0c0306b16416411de79aba07a2cd9505f3e5/image-png/Screenshot%202026-12-09%20162207.png)
![](https://fabricate.hackclub-assets.com/a36399fe62589b8f33285926a2d8c6586693e17da0962618dce145114a1fd914/image-png/Screenshot%20%283876%29.png)
![](https://fabricate.hackclub-assets.com/acf739631f50962999a07e94a17b2c1bee5a5aa4703dc11f52131e646a36b2eb/image-png/Screenshot%20%283877%29.png)
![](https://fabricate.hackclub-assets.com/b6b7cd61cf612ed943e8d6544c53a24394afc419bea1098ab285389dc82a0152/image-png/Screenshot%20%283878%29.png)
![](https://fabricate.hackclub-assets.com/843f28d759243f70b4f6839cd362379eb62c95d90422e8d306ea591b264f3af5/image-png/Screenshot%20%283879%29.png)
![](https://fabricate.hackclub-assets.com/199938cab7af899c79e0896404c31d356d9d92041d28bf9ca2fc9b82141fd701/image-png/Screenshot%202026-12-09%20153428.png)
![](https://fabricate.hackclub-assets.com/441306a0987f348a421c36bcc3a956318578ce1a68f0793bd192028ad5b8e474/image-png/Screenshot%20%283861%29.png)

**Total time spent: 7h**
