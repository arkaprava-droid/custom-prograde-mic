---
title: "Prograde Microphone"
github: "https://github.com/arkaprava-droid/custom-prograde-mic"
description: "A custom USB microphone PCB built around an 16mm Large Diaphragm."
created_at: "2026-12-03"
total_time: "31h 18m"
---

# December 3, 2026: Planning board size according to encloure

**Date:** December 3, 2026 
**Time Spent:** 36 minutes

---

## Overview
Before getting into the actual circuit design, I wanted to figure out how much space I had to work with. Since I'm designing this microphone PCB to fit inside an existing enclosure, getting the dimensions right from the beginning was important.

I spent this session measuring the enclosure, checking the internal space, and figuring out the maximum PCB dimensions I could work with without running into clearance or mounting issues.

## What I Worked On

- **Enclosure measurements:** I checked the internal dimensions, mounting points, and available clearance to understand how much room I had for the PCB.
- **PCB size comparison:** After figuring out the maximum possible board dimensions, I compared them with my current PCB design to see whether everything would fit comfortably.

I wanted to make sure the board wouldn't just fit on paper but would also sit properly inside the actual microphone body.

**Total Time Spent: 36 minutes**

---

![](https://fabricate.hackclub-assets.com/58dce6bcb05b9e30e84de949f5e0a6627ceb0051ef874dacbb149ee6d0b51397/image-jpeg/WhatsApp%20Image%202026-12-03%20at%202.59.55%20PM.jpeg)

**Total time spent: 36m**

# December 3, 2026: Component Selection

**DateL** December 3, 2026
**Time:** ~1hr30mins

**Main Focus:** Component selection and hardware architecture.

---

## Overview
With the enclosure dimensions roughly figured out, I moved on to selecting the main components for the microphone.

My target was to achieve **24-bit audio at a 48 kHz sampling rate**. I initially looked into single-chip solutions, but after comparing the available options and considering the hardware I wanted to build, I decided to go with a modular two-chip architecture consisting of a dedicated audio ADC and a microcontroller.

The idea is to let each chip handle a specific job instead of trying to squeeze everything into one component.

## Components I've Selected

**1. Audio ADC — Texas Instruments PCM1808**

This will handle the analog-to-digital conversion. The signal coming from the microphone's analog front-end will be converted into a 24-bit digital audio stream.

**2. USB Audio Controller — STM32F4 Series**

I needed a microcontroller that could receive digital audio through I²S and send it directly to my computer over USB using USB Audio Class (UAC).

The STM32F4 series looked like a suitable option because of its built-in USB peripheral and audio interface support.

**3. Power Regulation — AP2112K-3.3**

For power regulation, I selected the AP2112K-3.3 LDO. It will convert the incoming 5V USB supply into a regulated 3.3V rail.

Since this is an audio project, I also wanted to pay attention to power supply noise rather than simply using any available regulator.

**4. USB Interface and Protection**

For the USB connection, I selected:

- USB-B female receptacle as the input interface.
- USBLC6-2SC6 for ESD protection.

The protection IC will help protect the USB interface from electrostatic discharge when connecting or disconnecting the cable.

**5. Analog Front-End — OPA1652**

For the microphone's analog section, I shortlisted the OPA1652 low-noise operational amplifier.

It will be used to buffer and amplify the relatively weak signal coming from the 16mm condenser/electret microphone capsule before sending it to the PCM1808 ADC.

## Final Thoughts

At this point, I had a rough idea of how the entire system would work. The microphone capsule would feed the analog front-end, the PCM1808 would convert the signal into digital audio, and the STM32 would take care of sending that audio to the computer over USB.

This modular approach gave me a clearer direction for the schematic design, so I decided to move forward with it.

**Total Time Spent: 1 hour 30 minutes**

---

![](https://fabricate.hackclub-assets.com/66c2d3316d90a753f400de2544f288d48c63d02b5ad1ec6ccb52e0f1f04c5326/image-jpeg/WhatsApp%20Image%202026-12-03%20at%202.59.53%20PM.jpeg)

**Total time spent: 1h 30m**

# December 4, 2026: Designing the USB Power & Analog Regulation Stage

**Date:** December 4, 2026 
**Time Spent:** ~2.6 hours.

**Main Focus:** Footprint selection and schematic design (USB power, ESD protection, and 3.3V LDO).

---

## Overview
Today I finally started working on the schematic in KiCad!
Instead of jumping straight into the audio circuitry, I decided to start with the power section. Audio circuits can be quite sensitive to power supply ripple and noise, especially when the board is powered directly from a computer's USB port.

My goal was pretty straightforward: take the incoming 5V USB power, add the necessary protection and filtering, and generate a clean 3.3V rail for the analog section.

## 1. Choosing Components and Making Them Easy to Hand-Solder

Before connecting anything, I spent some time going through component symbols and footprints.

One thing I had to keep in mind throughout this project was that I would be assembling the PCB myself. I don't have a reflow oven or a proper hot-air setup, so choosing components that I could realistically solder using a regular soldering iron was important.

For the main ICs (`STM32F401`, `OPA1652`, and `PCM1808`), I checked the available package variants and looked for parts with exposed gull-wing leads rather than leadless QFN packages.

It might seem like a small decision, but I didn't want to end up with a PCB full of components that I couldn't actually assemble.

## 2. USB Input and ESD Protection (`J1` and `U5`)

I started the circuit with a 4-pin USB-B interface (`J1`) connected to the `USBLC6-2SC6` ESD protection IC (`U5`).

I placed the protection IC immediately after the USB connector, before the bulk capacitors. The idea was to give electrostatic discharge a path to ground before it could reach and potentially damage the rest of the circuit.

While wiring the USB data lines, I actually caught a small but important mistake.

I had initially labelled Pin 6 as `D+`. After checking the internal schematic of the USBLC6-2SC6, I noticed that Pins 1 and 6 are internally connected to `D-`, while Pins 3 and 4 are connected to `D+`.

I corrected the connection before moving forward. A mistake like this could have caused unnecessary troubleshooting later.

I also added a **10µF ceramic capacitor (`C1`)** after the VBUS output of the protection section to help smooth out voltage fluctuations when connecting the USB cable.

I went with an X5R/X7R capacitor rated for 16V/25V to account for DC bias effects and avoid polarity-related issues during assembly.

## 3. Filtering the USB Supply and Generating 3.3V

One thing I didn't want was high-frequency noise from the computer's USB supply making its way directly into the microphone's analog circuitry.

To deal with that, I added a small filtering stage before the LDO.

**Ferrite Bead (`FB1`)**

I placed a 600Ω @ 100MHz ferrite bead in series with the USB supply. This separates the raw USB VBUS from a filtered supply rail that I named `A_VBUS` (Analog VBUS).

**3.3V LDO (`AP2112K-3.3`)**

Next, I connected `A_VBUS` to the AP2112K-3.3 LDO (`U4`).

I selected this regulator because of its low dropout voltage, ripple rejection characteristics, and relatively comfortable 0.95mm pin pitch for hand-soldering.

For the surrounding components, I added:

- `EN` (Pin 3) connected directly to `VIN` (Pin 1), so the regulator switches on automatically when USB power is available.
- A 1µF input capacitor (`C2`) close to the VIN pin.
- A 10µF output capacitor (`C3`) connected to VOUT (Pin 5).

Together, these components establish the `3.3V_ANALOG` supply rail for the rest of the circuit.

## Datasheets

- [AP2112 Datasheet](https://www.diodes.com/assets/Datasheets/AP2112.pdf)
- [USBLC6-2SC6 Datasheet](https://media.digikey.com/pdf/Data%20Sheets/UTD%20Semi%20PDFs/USBLC6-2SC6.pdf)

## Current Schematic Status

At the end of this session, the USB input, ESD protection, filtering, and 3.3V regulation sections were in place.

There was still plenty of circuitry left to design, but getting the power section done gave me a good starting point for the rest of the schematic.

![](https://fabricate.hackclub-assets.com/895ced0bf572859b2f97871450783192b1a8c0c843a4971e3657f5248b144522/image-png/Screenshot%20%283786%29.png)


**Total Time Spent: 2 hours 36 minutes**

---

**Total time spent: 2h 36m**

# December 5, 2026: STM32F401RBT6 and Audio Bridge

**Date:** December 5, 2026 (entry1)
**Time Spent:** 3 hours (12:00 AM – 3:00 AM)

**Main Focus:** Microcontroller selection, datasheet verification, power separation, USB/SWD connections, and external clock configuration.

---

## Overview
This was a late-night session, and I spent most of it working on the microcontroller section of the schematic.

Since I'm using a two-chip architecture, the STM32 will handle the digital side of things. It needs to receive audio data from the PCM1808 through I²S and then send that data to my computer over USB using USB Audio Class.

I wanted to get the microcontroller connections right before moving on to the PCB layout. So, I spent quite a bit of time going through the STM32F401RBT6 datasheet and checking the actual pin configurations.

That turned out to be worth it because I caught a few mistakes before they could become PCB problems.

## 1. Choosing the STM32F401RBT6 (LQFP-64)

Initially, I was considering the `UFQFPN-48` package (`STM32F401CRUx`).

However, after comparing the package dimensions and pin arrangements in the datasheet, I decided to switch to the `STM32F401RBT6` in the **LQFP-64 package**.

There were two main reasons behind this decision.

**Easier hand-soldering and debugging**

Unlike QFN packages, the LQFP-64 has exposed gull-wing pins around all four sides. This makes it much easier to solder with a regular iron, inspect the connections, and probe individual pins using a multimeter.

Since I'll be assembling the board myself, this was a pretty important factor.

**More GPIO pins for future expansion**

Both variants share the same 84 MHz ARM Cortex-M4 core, USB 2.0 peripheral, and I²S capabilities.

However, the LQFP-64 version provides 50 GPIOs instead of 36, giving me some extra room for future additions like a hardware mute button or status LEDs. I don't have any immediate plans for those, though.

## 2. Separating the Analog and Digital Power Rails

One of the more important decisions I made during this session was separating the 3.3V supply into two different domains:

- `3.3V_ANALOG`
- `3.3V_DIGITAL`

The reason is simple: the STM32 runs at a relatively high clock frequency, and its digital switching activity can introduce noise into the power supply.

I didn't want that noise interfering with the sensitive microphone preamp and ADC circuitry.

While checking the STM32 datasheet, I also caught a mistake in the core regulator capacitor connection.

I had initially placed a 100nF capacitor (`C13`) on the STM32's `VCAP1` pin (Pin 30). However, the datasheet specifies a **4.7µF low-ESR ceramic capacitor** for this connection.

I replaced it with the correct value before continuing. Definitely one of those things that makes reading the actual datasheet worthwhile!

## 3. Checking Pin Connections and Fixing Routing Mistakes

After the power connections, I went through the STM32 pinout carefully and compared it against my schematic.

During this check, I noticed that I had initially assigned some important pins incorrectly.

The `PA11`/`PA12` USB connections and `SWDIO`/`SWCLK` programming connections were mapped to the wrong GPIOs (`PC10`/`PC11` and `PC13`/`PC14`).

I corrected the assignments to:

- Pin 44 — `PA11`
- Pin 45 — `PA12`
- Pin 46 — `PA13` / `SWDIO`
- Pin 49 — `PA14` / `SWCLK`

I also simplified the programming interface to avoid taking up unnecessary space inside the microphone enclosure.

Instead of adding separate physical BOOT0 buttons, I connected `BOOT0` (Pin 60) permanently LOW through a **10kΩ pull-down resistor (`R1`)**.

For programming and debugging, I added a 5-pin SWD header (`J2`) with:

- `3.3V_DIGITAL`
- `SWDIO`
- `SWCLK`
- `GND`
- `NRST`

I also added a 100nF filter capacitor (`C14`) on the reset line.

This should let me flash and debug the STM32 using an ST-Link V2 without needing a bulky programming connector permanently installed.

## 4. Adding a 12 MHz External Crystal

Next, I worked on the STM32's clock circuit.

USB Full-Speed requires a fairly accurate clock, and relying on the internal 16 MHz RC oscillator could lead to clock accuracy issues. This could potentially cause USB enumeration problems or unstable audio streaming.

To avoid that, I decided to add an external **12 MHz crystal (`Y1`)**.

I connected it between:

- `PH0` — OSC_IN (Pin 5)
- `PH1` — OSC_OUT (Pin 6)

I also added two 12pF load capacitors (`C15` and `C16`).

Apart from providing a more accurate clock reference, the external crystal also works with the STM32's internal audio PLL to generate the clock frequencies needed by the PCM1808.

My target was a clean, low-jitter **12.288 MHz Master Clock (MCK)** for the ADC.

At this point, the main microcontroller connections were in place, and I could move on to the digital audio interface.

**Total Time Spent: 3 hours**

---

![](https://fabricate.hackclub-assets.com/734fa024d52a9c64962944cbf142fbd6e29fc7b0fdceed33a3489140fa505f08/image-png/Screenshot%20%283791%29.png)
![](https://fabricate.hackclub-assets.com/ae96d8a611c94e5a677a96aa3fd95cc3a4eda1216986bdd28149d65ff6ce69c4/image-png/Screenshot%20%283792%29.png)

**Total time spent: 3h**

# December 5, 2026: Integrating the PCM1808 Audio ADC with STM32

**Date:** December 5, 2026 (entry2)
**Time Spent:** ~2.5 hours.

**Main Focus:** I²S configuration, clock generation, ADC operating modes, and digital audio connections.

---

## Overview

After getting most of the STM32 section done, I moved on to connecting the PCM1808 audio ADC.

This was one of the more interesting parts of the schematic because I had to figure out exactly how the two chips would communicate and, more importantly, which one should generate the audio clocks.

I spent a couple of hours going through the TI PCM1808 EVM schematic and the STM32 datasheets before making the connections in KiCad.

## 1. Understanding the I²S Interface

The PCM1808 sends its converted audio data through an I²S interface.

To get the audio data across, I needed to connect four main signals:

- `SCKI` — System Clock
- `LRCK` — Word Select / Left-Right Clock
- `BCK` — Bit Clock
- `DOUT` — Digital Audio Data Output

I then checked the STM32F401's available I²S interfaces.

It has two main options: `I2S2` and `I2S3`.

After comparing their documentation, I found that both can handle the standard audio interface requirements for this project. The main differences I came across were their pin mappings (Alternate Function 5 versus Alternate Function 6) and a negligible difference in the power consumption figures I reviewed (1.90 µA/MHz versus 1.67 µA/MHz).

So, rather than committing to one immediately, I decided to use whichever interface gives me cleaner PCB routing.

## 2. Deciding Who Generates the Audio Clocks

This was probably the biggest decision of this session.

I had two options:

1. Make the PCM1808 the I²S Master.
2. Make the STM32 the I²S Master.

After looking into both configurations, I decided to configure the **STM32 as the Master and the PCM1808 as the Slave**.

Here's why.

The STM32F401 has a dedicated internal audio PLL (`PLLI2S`) that can generate the required audio clock signals.

By making the STM32 the master, it can generate the Master Clock (`MCK`), Word Select (`LRCK`), and Bit Clock (`BCK`) and provide them directly to the PCM1808.

If I had made the ADC the master, I would have needed an additional external clock source for its system clock.

Using the STM32 for clock generation seemed like a cleaner solution because it saves board space, avoids adding another oscillator circuit, and keeps the audio clocking under the microcontroller's control.

## 3. Configuring the PCM1808 Hardware Modes

Next, I had to configure the PCM1808 to operate in Slave mode and output standard 24-bit I²S audio.

The relevant configuration pins are:

- `MD0`
- `MD1`
- `FMT`

After checking the official TI PCM1808 EVM schematic, I decided to connect all three pins to GND through **10kΩ pull-down resistors**.

I briefly considered connecting these pins to STM32 GPIOs so that I could change the configuration through software.

However, this microphone will always use the same operating mode and audio format, so I didn't really need that flexibility.

Hardwiring the configuration gives me a stable hardware setup and also frees up three GPIO pins on the STM32 for possible future additions.

## Datasheets and References

- [TI PCM1808 EVM User Guide](https://www.ti.com/lit/ug/sbau349/sbau349.pdf)
- [STM32F401RB Documentation](https://www.st.com/en/microcontrollers-microprocessors/stm32f401rb.html)
- [TI PCM1808 Datasheet](https://www.ti.com/lit/ds/symlink/pcm1808.pdf)

## Final Thoughts

With the I²S connections and operating modes figured out, the digital audio path was starting to take shape.

The next thing I needed to work on was the analog side of the microphone, where the actual signal from the capsule would be amplified and prepared for conversion.

**Total Time Spent: 2 hours 30 minutes**

---

![](https://fabricate.hackclub-assets.com/86dd2e066a066c40ccdbcf4657263e05631c7ff0afd291e0d1f6ce056c9400b9/image-png/Screenshot%20%283793%29.png)

**Total time spent: 2h 30m**

# December 5, 2026: Designing the OPA1652 Preamp Stage

**Date:** December 5, 2026 (entry3)
**Time Spent:** ~3 hours.

**Main Focus:** Analog front-end design, microphone biasing, gain configuration, and schematic verification.

---

## Overview

Now that the STM32 and PCM1808 sections were mostly figured out, I moved on to what is arguably one of the most important parts of the microphone: the analog front-end.

The 16mm electret condenser capsule produces a relatively weak signal, usually in the millivolt range. Feeding that directly into the ADC wouldn't be ideal, so I needed a low-noise amplification stage to bring the signal up to a more suitable level.

For this, I decided to use the **Texas Instruments OPA1652AIDGK**, a dual operational amplifier.

I spent this session working out the power connections, microphone biasing, virtual ground, and feedback network.

## 1. Figuring Out the Correct Power Supply

While going through the OPA1652 datasheet, I noticed an important detail that changed my initial power arrangement.

The OPA1652 requires a minimum supply voltage of **4.5V** and supports operation from 4.5V to 36V.

Initially, I was planning to power the analog section directly from my `3.3V_ANALOG` rail. Obviously, that wouldn't work because it falls below the IC's minimum operating voltage.

So, I changed the arrangement.

I connected Pin 8 (`V+`) directly to the filtered `A_VBUS` 5V rail and connected Pin 4 (`V−`) to GND.

This also means that the OPA1652 and the PCM1808 analog supply will use the same filtered 5V source.

## 2. Powering the Microphone Capsule and Creating a Virtual Ground

Since the entire analog circuit operates from a single 5V supply, I couldn't simply treat GND as the centre of the audio signal.

An audio waveform normally swings both above and below its reference voltage. But with a 0V–5V single-supply circuit, the negative half of the waveform would get clipped.

To avoid this, I needed to bias the audio signal around approximately **2.5V**.

I built two separate networks for this.

**A. Microphone Capsule Bias (`V_MIC`)**

The 16mm electret capsule has a built-in JFET impedance converter that requires DC power to operate.

For this, I filtered the `A_VBUS` supply through:

- 1kΩ resistor
- 47µF polarized electrolytic capacitor

I then used a 2.2kΩ bias resistor to supply the microphone capsule.

The idea was to keep the capsule's power supply reasonably clean and reduce the amount of USB-related noise reaching the microphone input.

**B. Creating the 2.5V Virtual Ground (`2.5V_BIAS`)**

For the audio signal itself, I created a mid-rail reference using two **10kΩ resistors** connected in series between `A_VBUS` and GND.

This produces approximately 2.5V at their midpoint.

I also added a 10µF capacitor to help stabilize and filter this reference.

I actually made a small wiring mistake here initially: I accidentally connected the two resistors in parallel instead of series, which would have pulled the node directly towards 5V.

After checking the connections, I corrected them into a proper voltage divider.

**Why I didn't use the PCM1808's VREF pin**

I also looked into using the PCM1808's internal `VREF` pin as the 2.5V reference.

However, after checking the datasheet, I found that this pin is an unbuffered internal reference intended for decoupling, not for supplying external bias networks.

Loading it with external resistors could affect the ADC's noise performance.

So, I decided to keep the two circuits separate and generate my own `2.5V_BIAS` reference.

## 3. Setting the Preamplifier Gain

Once the biasing network was ready, I moved on to configuring the OPA1652 feedback network.

I configured Channel A as a non-inverting amplifier.

The feedback network consists of:

- 10kΩ feedback resistor (`OUTA` to `INA-`).
- 1kΩ resistor in series with a 22µF polarized capacitor to GND.

This arrangement gives the amplifier a DC gain of approximately 1×, keeping its output centred around the 2.5V bias voltage.

For AC audio signals, the capacitor effectively removes the resistor's DC-blocking effect, allowing the amplifier to operate with a gain of:

\[
A_v = 1+\frac{10k\Omega}{1k\Omega}=11
\]

That gives approximately **21dB of voltage gain**.

I wanted to get enough amplification from the relatively weak microphone signal without unnecessarily complicating the circuit.

## 4. What About the Unused Op-Amp Channel?

Since this is a mono microphone, I only need one channel of the dual OPA1652.

However, I didn't want to leave the second channel floating.

Unused op-amp inputs can pick up noise and potentially cause unwanted oscillations or unstable behaviour.

So, I configured Channel B as a unity-gain buffer:

- `INB+` (Pin 5) connected to `2.5V_BIAS`.
- `INB-` (Pin 6) connected directly to `OUTB` (Pin 7).

This keeps the unused channel in a defined operating state instead of leaving its inputs disconnected.

## 5. Wrapping Up the Schematic and Running ERC

Once all the major circuit blocks were connected, I spent some time cleaning up the schematic in KiCad.

I arranged the circuit from left to right so that the signal flow was easier to follow, starting from the microphone input and ending at the USB interface.

I also ran KiCad's **Electrical Rules Checker (ERC)** to catch any remaining connection issues.

It flagged a few things that I had to sort out.

**Unused STM32 pins**

I added `No Connect` flags to the unused STM32 GPIO pins so KiCad wouldn't treat them as accidentally floating connections.

**Fixing PWR_FLAG errors**

ERC initially complained that the `VBUS`, `A_VBUS`, and `GND` nets weren't being driven by any power output pins.

This happened because KiCad treats the passive USB connector pins as passive connections rather than active power sources.

I initially placed `PWR_FLAG` symbols on the LDO outputs as well, but that created another error because KiCad saw two power output pins connected together.

After removing those extra flags and placing `PWR_FLAG` only on the appropriate supply nets (`VBUS`, `A_VBUS`, and `GND`), the power-related errors were cleared.

**Footprint assignments**

ERC and the schematic checks also reminded me that `U2` (PCM1808) and `U3` (OPA1652) still needed proper footprint assignments.

I assigned the footprints to the ADC and selected the `DGK8-M` variant for the OPA1652, which has slightly longer pads and should make hand-soldering a little easier.

## Datasheets

- [OPA1652 Datasheet](https://www.ti.com/lit/ds/symlink/opa1652.pdf)
- [PCM1808 Datasheet](https://www.ti.com/lit/ds/symlink/pcm1808.pdf)

## Final Thoughts

This was a pretty productive session. The analog front-end was finally taking shape, and I had the main power, biasing, amplification, and ADC connections in place.

I also got the schematic organized and worked through the ERC errors, which means I'm much closer to moving into the actual PCB design.

**Total Time Spent: 3 hours**

---

![](https://fabricate.hackclub-assets.com/811e84c16a6eb7d562b5afd7f88b6512008a44b67ba6f0386388d03ea3abb1a1/image-png/Screenshot%20%283800%29.png)
![](https://fabricate.hackclub-assets.com/2b1d69d3367fcc22a9d69dbb7035d579d49d565c64bccd7e445bcd70af13692b/image-png/Screenshot%202026-12-05%20213858.png)
![](https://fabricate.hackclub-assets.com/c9648c446fd8f96272aeb8b640a53a35d46868ecec097bccbc504749148f2a47/image-png/Screenshot%20%283803%29.png)
![](https://fabricate.hackclub-assets.com/5a88b4d7c35bf74de86bca373e2c9de4efd682fe91c46fa42568114cf8a3c85b/image-png/Screenshot%20%283804%29.png)
![](https://fabricate.hackclub-assets.com/fb3f624440a60f5eb0a5832f49d05ec932104333b23a04dc1bd0c958fe21ba44/image-png/Screenshot%20%283798%29.png)
![](https://fabricate.hackclub-assets.com/2cecce79612de4d1a3e619f777b22ae225f098d152152f0abe968fe89cd1fb31/image-png/Screenshot%20%283799%29.png)

**Total time spent: 3h**

# December 6, 2026: Assigning the Footprints

**Date:** December 6, 2026 
**Time Spent:** ~24 minutes.

**Main Focus:** Footprint selection and preparing the schematic for PCB layout.

---

## Overview

I started the day by going through the schematic and assigning footprints to the components.

This might sound like a pretty straightforward task, but I had to be careful with my choices.

Since I'll be assembling this PCB myself using a regular soldering iron (I don't have a stencil, hot-air station, or reflow oven 🥲), I wanted to avoid unnecessarily tiny components wherever possible.

My main priority was to make the board practical to assemble without compromising too much on the design.

## 1. Choosing Footprints for SMD Passives

For the standard resistors, ceramic capacitors, and the ferrite bead (`FB1`), I decided to use **0805 HandSolder footprints**.

Some of the footprints I selected were:

- `R_0805_2012Metric_Pad1.20x1.40mm_HandSolder`
- `C_0805_2012Metric_Pad1.18x1.45mm_HandSolder`

I went with 0805 because they're relatively comfortable to handle with tweezers and a regular soldering iron.

The HandSolder variants also have slightly extended copper pads, which should make it easier to heat the pads and component leads without struggling with very tight spacing.

For the larger polarized capacitors (10µF, 22µF, and 47µF), I wanted to keep everything surface-mount rather than using bulky radial capacitors.

I therefore selected SMD tantalum capacitor footprints with HandSolder variants:

`CP_EIA-3528-21_Kemet-B_HandSolder`

These have larger rectangular pads, making them easier to work with during manual assembly.

## 2. Crystal and Main IC Packages

**12 MHz Crystal (`Y1`)**

Initially, I selected the `Crystal_SMD_HC49-SD_HandSoldering` footprint.

However, after looking at the actual pad dimensions, I felt that the solder pads were unnecessarily large for my board.

So, I switched to the standard `Crystal_SMD_HC49-SD` footprint instead.

It still has exposed leads on both sides, making it reasonably manageable to solder by hand while keeping the component relatively low-profile.

**Main ICs (`U1`, `U2`, and `U3`)**

For the active components, I assigned their respective package footprints:

- `STM32F401RBT6` — `LQFP-64_10x10mm_P0.5mm`
- `PCM1808PWR` — `PCM1808:DGK8-M`
- `OPA1652AIDGK` — `OPA1652:DGK8-M`

These packages have fixed lead pitches of 0.5mm and 0.65mm, so I'll need to be a little more careful when soldering them.

My plan is to use flux and drag-soldering for the fine-pitch ICs.

## 3. Selecting Connectors and Off-Board Connections

I also went through the connectors because not every connection on the board serves the same purpose.

**USB Input (`J1`)**

For the USB input, I assigned a 4-pin right-angle JST-XH through-hole header:

`JST_XH_S4B-XH-A-1_1x04_P2.50mm_Horizontal`

This will connect to a pre-wired panel-mount USB-B jack.

I chose this arrangement to keep the external USB connection flexible while ensuring the connector is properly oriented.

**ST-Link V2 Programming (`J2`)**

I didn't want a permanent programming header taking up unnecessary space on the board, especially since I'll only need to flash the STM32 occasionally.

Instead, I selected an unpopulated SMD footprint:

`PinHeader_1x05_P2.54mm_Vertical_SMD_Pin1Left`

The idea is to tin the exposed pads and temporarily hold Dupont jumper wires against them when programming the board.

**Microphone Capsule Connection (`J3`)**

For the microphone capsule, I selected:

`SolderWire-0.5sqmm_1x02_P4.6mm_D0.9mm_OD2.1mm`

The 4.6mm spacing gives me enough room between the two connections, while the additional unplated strain-relief holes allow me to loop the microphone wires through the PCB.

This should help prevent accidental tugs from pulling the wires directly off the solder pads.

## Final Thoughts

With the footprints assigned, the schematic was finally ready to be brought into KiCad's PCB Editor.

I tried to make every footprint choice with the actual assembly process in mind. There's no point designing a compact PCB if I can't realistically solder the components onto it myself!

**Total Time Spent: 24 minutes**

---

![](https://fabricate.hackclub-assets.com/eed50f2649865094a00702d8c039d7f45af72b7d86351a21ca9c26772d862c3e/image-png/Screenshot%20%283808%29.png)

**Total time spent: 24m**

# December 7, 2026: PCB Outline & Footprint Re-assignment

**Date:** December 7, 2026
**Time Spent:** ~1 hour 42 minutes.

**Main Focus:** PCB dimensions, mounting holes, footprint corrections, and configuring the 4-layer stackup.

---

## Overview

I spent some time working on the physical structure of the PCB today.

Before getting too deep into component placement and routing, I wanted to make sure the board would actually fit inside the microphone enclosure.

I also caught a couple of footprint mismatches after importing the schematic into the PCB Editor, so I fixed those before moving forward.

I decided to switch the design from a 2-layer to a **4-layer PCB**.

## 1. Drawing the PCB Outline

Using measurements from a digital caliper, I started drawing the board outline on KiCad's `Edge.Cuts` layer.

The microphone enclosure isn't perfectly rectangular. It tapers slightly towards the bottom, so I needed a custom trapezoidal PCB rather than a standard rectangular one.

The dimensions I settled on were:

- Top width: 35.9mm
- Bottom width: 32.9mm
- Length: 45.3mm

I also needed to account for the two mounting screws inside the housing.

The screw centres sit very close to the outer edges of the PCB. Creating normal circular drill holes would have meant cutting through the board's perimeter.

So, instead of using full circular holes, I created two semicircular side notches approximately 21.6mm down from the top edge.

I measured the screw hardware as well:

- Screw shaft: 3.2mm
- Screw head: 3.9mm

The idea is to let the screw heads overlap the notched edges and hold the PCB securely against the microphone chassis.

## 2. Fixing Two Incorrect IC Footprints

After importing the schematic into the PCB Editor, I noticed that two of the main IC footprints didn't match the actual components.

This was something I wanted to fix before starting placement or routing.

**PCM1808PWR (`U2`)**

The PCM1808 had been imported with an 8-pin footprint, even though the actual component uses a 14-pin package.

I removed the incorrect assignment and replaced it with:

`Package_SO:TSSOP-14_4.4x5mm_P0.65mm`

**OPA1652AIDGK (`U3`)**

The OPA1652 had also imported incorrectly, showing a 4-pin footprint instead of its actual 8-pin package.

I changed it to:

`Package_SO:VSSOP-8_3x3mm_P0.65mm`

These mismatches would have caused major problems during PCB routing and, more importantly, the actual components wouldn't have matched the pads on the finished board.

Catching them now saved me from a much bigger headache later.

## 3. Switching to a 4-Layer PCB

One of the bigger changes I made today was upgrading the board from a 2-layer design to a **4-layer stackup**.

The new arrangement is:
- F.Cu : Top signal layer
- In1.Cu : Dedicated GND plane
- In2.Cu : Power plane
- B.Cu : Bottom signal layer

The reason behind this decision was the amount of digital and analog circuitry I needed to fit into a relatively small space.

The board has sensitive microphone audio signals, high-speed USB connections, I²S clock lines, and multiple power rails.

Trying to fit everything onto two copper layers would make routing much more difficult and could force me to compromise on the ground return paths.

With two additional internal layers, I can keep a more continuous ground reference, distribute power more cleanly, and use the outer layers for component connections and signal routing.

I also wanted to keep the analog and digital sections physically separated as much as possible.

## Final Thoughts

The physical PCB outline is now defined, the mounting notches are in place, and the two incorrect IC footprints have been fixed.

Moving to four layers also gives me more flexibility when it comes to separating the different sections of the circuit.

With the basic board structure ready, I could finally start focusing on the actual component placement.

**Total Time Spent: 1 hour 42 minutes**

---

![](https://fabricate.hackclub-assets.com/7158ab76191361386aa1591fda0b795bd8fda0331c94b393a81f7a7ee3142b0c/image-png/Screenshot%20%283822%29.png)
![](https://fabricate.hackclub-assets.com/7f2660a9bcd11d5766052763c07d70bef97e57ee87ab56e8eba5b34a094737bb/image-png/Screenshot%20%283823%29.png)
![](https://fabricate.hackclub-assets.com/da7586a238df09015652d4d914d8976f703983d515fb6a52e5329a3bd10a855d/image-png/Screenshot%20%283824%29.png)

**Total time spent: 1h 42m**

# December 7, 2026: Layout management

**Date:** December 7, 2026
**Time Spent:** ~4 hours.

**Main Focus:** Initial component placement, power section layout, STM32 placement, and clock circuit positioning.

---

## Overview

Finally started working on the actual PCB layout!

Rather than immediately trying to route everything, I decided to focus on getting the main components and circuit blocks into their proper positions first.

Since this is a mixed-signal audio board, I wanted to establish a clear separation between the power section, digital circuitry, and sensitive analog components.

I also ran into a small space issue with the original crystal footprint, which forced me to make a change during placement.

## 1. Positioning the USB and Power Section

I started with the USB input and power regulation components.

I placed `J1`, `U4`, `U5`, `U6`, and their associated filtering capacitors along the bottom edge of the PCB.

The idea was to keep the power input and regulation circuitry together in one area instead of spreading them across the board.

This also gave me a clearer separation between the power section at the bottom and the analog audio circuitry that would eventually occupy the upper part of the PCB.

## 2. Changing the Crystal Footprint

While placing the STM32 clock circuit, I ran into a problem with the original HC-49 crystal footprint.

It was simply too bulky for the available space.

The crystal was taking up room near the mounting holes on my compact 35.9mm × 45.3mm PCB, and I couldn't position it where I originally wanted.

So, I decided to switch the schematic symbol to `Crystal_GND23_Small` and move towards a smaller SMD crystal package.

My original plan was to place the crystal and its two 12pF load capacitors (`C15` and `C16`) as close as possible to the STM32's `PH0` and `PH1` oscillator pins.

Unfortunately, I couldn't get the exact placement I wanted because of the limited space around the mounting hole.

It's something I'll need to revisit later. 😭

## 3. Positioning the STM32 and Its Decoupling Capacitors

Next, I focused on the STM32F401RBT6 (`U1`).

I placed it roughly in the centre of the PCB and started arranging its decoupling capacitors around the supply pins.

I briefly considered rotating the MCU by 45 degrees into a diamond orientation to create more room for the crystal near the left mounting hole (`H1`).

However, after looking at the surrounding components and connection paths, I decided to keep the STM32 at **0-degree rotation**.

Rotating a QFP package like this increases its X/Y bounding box, which would have made the surrounding area more crowded.

It would also have made the USB, power, and I²S connections harder to organize.

Keeping the MCU in its normal orientation gives me cleaner routing directions and makes it easier to position the decoupling capacitors close to their respective supply pins.

I specifically wanted the 100nF bypass capacitors to sit within approximately 1–2mm of their corresponding `VDD`/`VDDA` pin clusters.

## Final Thoughts

This session was mostly about getting the foundation of the PCB layout right.

The power section is positioned, the STM32 is in place, and I've started organizing its supporting components.

The crystal placement still needs some work, but I decided not to force a layout that would create even more problems later.

**Total Time Spent: 4 hours**

---

![](https://fabricate.hackclub-assets.com/d5c9d232f1ca32bcc6498826480b26d57af5802ec632278237a75e7080754e18/image-png/Screenshot%20%283839%29.png)
![](https://fabricate.hackclub-assets.com/aaab4bc7809ddba53726fa1890728726775d27e7d2d4b3630523bf86a63a9540/image-png/Screenshot%202026-12-07%20213510.png)

**Total time spent: 4h**

# December 8, 2026: PCB Component Placement and Layout Refinement

**Date:** December 8, 2026
**Time Spent:** ~5 hours.

**Main Focus:** Component placement, analog/digital separation, test points, and preparing the board for routing.

----

## Overview

Today I spent most of my time in KiCad's PCB Editor, working on the initial placement of all the components.

The schematic was already done, so the main challenge now was figuring out where everything should physically go on the board.

Since this is a compact mixed-signal microphone PCB, placement matters quite a bit. I wanted to avoid putting sensitive analog circuitry too close to the noisy digital components.

After several adjustments, I managed to get the initial placement of all the major components completed.

## 1. Separating the Analog and Digital Sections

One of my main priorities was creating separate physical areas for the analog and digital circuitry.

I divided the PCB into two main sections.

**Upper Section — Analog Front-End and ADC**

I grouped the microphone input, OPA1652 preamplifier, and PCM1808 ADC towards the upper section of the board.

These components are responsible for handling the weak analog microphone signal, so I wanted their connections to be as short and direct as possible.

Keeping them close together should help reduce unwanted interference and noise pickup along the sensitive audio path.

**Lower Section — Digital Circuitry and USB**

For the digital section, I placed the STM32F401RBT6 roughly in the centre of the board and kept the USB interface towards the bottom.

This arrangement gives the digital components their own area and helps keep the faster switching signals away from the microphone's analog front-end.

The STM32 handles the USB and I²S communication, so keeping its connections organized was also important for the upcoming routing stage.

## 2. Adding Test Points for Debugging

While placing components, I also started thinking about how I would actually test the board once it gets manufactured.

I didn't want to fill the PCB with unnecessary test points, especially with the limited space available.

Instead, I decided to add two dedicated ground test points:

- `TP1` — Near the upper analog/ADC section.
- `TP2` — Near the lower STM32 section.

Both are connected directly to the `GND` net.

Having two accessible ground references in different parts of the board should make it easier to probe power rails and signals using a multimeter or oscilloscope.

It also means I won't have to stretch a long ground lead across the PCB every time I want to check something.

## 3. What Still Needs Attention?

Although the initial component placement is complete, I still have a few things to review before starting the final routing.

**Decoupling Capacitors**

I need to double-check that every bypass capacitor is positioned as close as physically possible to its corresponding IC power pin.

This is especially important for the STM32 and the ADC.

**Clearance and Courtyard Checks**

Some of the components are quite close together because of the limited board dimensions.

I'll need to check their courtyards, connector spacing, test point accessibility, and mounting hole clearances.

I also need to make sure the copper zones can fill properly without leaving unwanted isolated islands.

**Preparing the I²S Connections**

The STM32 and PCM1808 may still need slight orientation adjustments to make the I²S connections easier to route.

The main signals I'll be dealing with are:

- `SCKI`
- `LRCK`
- `BCK`
- `DOUT`

I want to avoid unnecessary routing detours, especially around the fine-pitch IC pins.

## Final Thoughts

Getting all the components placed on the board was a pretty satisfying milestone.

The analog, digital, and power sections now have their own general areas, and I have a much clearer idea of how the traces will run.

There are still a few small placement adjustments to make, but the board is finally starting to look like an actual microphone PCB rather than just a schematic brought into the editor.

**Total Time Spent: 5 hours**

---

![](https://fabricate.hackclub-assets.com/67277e3e59bec86b27e5ba7cab7e3a3de028f96cdd6b86bc9aa17d41ac1b3202/image-png/Screenshot%20%283847%29.png)
![](https://fabricate.hackclub-assets.com/4c93d9b58fc73d1df8530f0d1bf8c015e73e13eae92ed2f4de6504ccf62a11d4/image-png/Screenshot%202026-12-08%20185413.png)

**Total time spent: 5h**

# December 9, 2026: Completing the PCB Routing

**Date:** December 9, 2026 
**Time Spent:** ~7 hours or more.

**Main Focus:** Full 4-layer PCB routing, analog/digital signal separation, power distribution, ground stitching, and Design Rules Checker (DRC).

---

## Overview

Today was a pretty big milestone for the project because I finally managed to route the entire 4-layer PCB!

I spent most of the session connecting the components, organizing the power distribution, and making sure the sensitive analog audio signals stayed away from the faster digital connections.

I also ran KiCad's Design Rules Checker (DRC) towards the end to catch any layout issues before considering the board ready for fabrication.

There were a few things to fix along the way, but overall, this was one of the most productive sessions so far.

## 1. Setting Up Net Classes and the 4-Layer Routing Strategy

Before starting the actual routing, I spent some time organizing the net classes and confirming the layer assignments.

I created two main net classes to keep the routing consistent.

**Default Net Class**

- Track width: 0.2mm
- Via diameter: 0.6mm
- Via drill: 0.3mm

This class handles the majority of the signal connections.

**Power Net Class**

- Track width: 0.5mm

I used this for the main power rails, including `VBUS`, `A_VBUS`, `3.3V_ANALOG`, and `3.3V_DIGITAL`.

The wider power traces should help reduce resistance and voltage drop, while the smaller signal traces give me enough flexibility to escape the fine-pitch pins on the STM32 and PCM1808.

For particularly tight IC pin connections, I also used 0.15mm traces where necessary.

## 2. Routing the Analog Audio Section First

I decided to start with the analog audio connections rather than routing the digital signals first.

The main signal path runs from the microphone capsule connector (`J3`), through the OPA1652 preamplifier (`U3`), and then through the RC anti-aliasing filter formed by:

- `C26`
- `R3`
- `C25`

From there, the signal goes directly into the PCM1808's `VINL` input.

I routed this section on the top copper layer (`F.Cu`), keeping the connections as short and direct as possible.

**Why I started with the analog section**

The microphone signal is relatively weak compared to the digital switching signals elsewhere on the board.

I didn't want fast clock transitions from the STM32 coupling into the analog signal path and increasing the noise floor.

Routing the analog section first allowed me to prioritize the quieter part of the PCB and give it the most direct paths without unnecessary vias.

I also paid attention to the `VREF` and `2.5V_BIAS` connections.

Rather than creating large copper pours for these reference signals, I kept them as short local traces with widths around 0.20mm–0.30mm.

Their decoupling capacitors were also placed close to the corresponding IC pins, with nearby ground vias to provide short return paths.

## 3. Routing the Digital I²S Connections

Once the analog section was in place, I moved on to the digital connections between the PCM1808 and STM32.

The main I²S signals are:

- `SCKI`
- `BCK`
- `LRCK`
- `DOUT`

I routed these through their respective **47Ω series damping resistors (`R4`–`R7`)** before connecting them to the STM32.

I also routed the SWD programming connections and the reset line (`NRST`).

For the reset connection, I made sure that it passes through its 100nF filter capacitor (`C14`) near STM32 Pin 7 before reaching the programming header (`J2`).

This completed the main digital communication and programming connections between the two ICs.

## 4. Creating Separate Power Zones

Next, I worked on the power distribution layer (`In2.Cu`).

Instead of routing every power connection as an individual thin trace, I decided to use separate copper zones for the main power rails.

I created dedicated zones for:

- `VBUS`
- `3.3V_ANALOG`
- `3.3V_DIGITAL`

I configured a minimum zone width of 0.30mm and a thermal spoke width of 0.50mm to help maintain clean copper connections.

The idea behind this arrangement was to distribute power through larger copper areas rather than relying entirely on narrow traces.

I also wanted to keep the analog and digital power domains separated so that switching activity on the digital supply wouldn't unnecessarily affect the analog section.

There was one exception: `3.3V_ANALOG` only needed to reach a single STM32 pin in this particular layout, so I used a direct 0.50mm trace instead of creating another unnecessary copper zone connection.

## 5. Ground Plane and Stitching Vias

For the second internal layer (`In1.Cu`), I kept a single continuous GND plane.

I deliberately avoided splitting the ground plane into separate analog and digital sections because I wanted to maintain a continuous reference and return path for the signals.

To improve the ground connections across the board, I added stitching vias along the boundary between the analog and digital sections.

The vias use:

- Diameter: 0.6mm
- Drill: 0.3mm
- Spacing: Approximately 3mm

I also added local ground vias near the decoupling capacitors to keep their ground connections short.

The idea was to maintain a low-impedance return path while improving the overall grounding arrangement.

## 6. Running DRC and Fixing the Issues

Once the main routing was complete, I ran KiCad's Design Rules Checker.

As expected, it found a few issues that needed attention.

Nothing too unusual, but I wanted to clear them before moving any further.

**Issue 1 — Unassigned Ground Layer**

During an earlier copper zone setup, I had forgotten to assign the second internal layer (`In1.Cu`) to the `GND` net.

Because of this, DRC flagged some of the ground vias with warnings such as:

`Via is not connected or connected on only one layer`

After checking the zone settings, I assigned `GND` correctly to `In1.Cu` and refilled the copper zones using the `B` shortcut.

That connected the previously isolated ground vias to the plane.

**Issue 2 — Board Edge and Silkscreen Violations**

DRC also caught a clearance issue near one of the capacitors.

`C26` Pad 1 was only 0.34mm away from the `Edge.Cuts` boundary, while my configured minimum clearance was 0.50mm.

I moved the capacitor slightly inward to resolve this.

There was also a silkscreen issue.

Some of the reference designator text was set to 0.70mm height, which was below my 0.80mm design rule minimum.

Instead of adjusting each reference individually, I bulk-edited the reference text to:

- Text height: 0.80mm
- Stroke thickness: 0.12mm

This brought the silkscreen settings in line with my design rules.

**Issue 3 — Isolated Copper Islands**

Finally, I noticed that the ground zones on the top copper layer (`F.Cu`) were leaving behind a few small disconnected copper areas.

These isolated copper pockets weren't connected to the main ground network and could potentially behave like unwanted antennas.

Since the internal `In1.Cu` layer already provides a continuous ground plane, I enabled **Remove islands: Always** for the `F.Cu` ground zone.

After refilling the zones, those isolated copper sections were removed.

## Final Thoughts

After several hours of routing and fixing DRC issues, the entire PCB is finally connected!

The analog audio path, digital I²S connections, power distribution, and ground plane are all in place.

I also managed to resolve the issues found during the final DRC pass, including the incorrectly assigned ground layer, edge clearance, silkscreen sizing, and isolated copper islands.

This is a pretty exciting milestone for me. What started as an idea for a custom USB microphone is now a fully routed 4-layer PCB design.

There is still more work ahead before I can call the project finished, but getting the routing done is a huge step forward.

**Total Time Spent: 7 hours**

---

# Project Progress Summary

The Prograde Microphone has progressed from initial enclosure measurements to a fully routed 4-layer PCB design.

**Current milestone:** Full 4-layer PCB routing completed.

**Next stage:** Final design review and preparation for PCB fabrication and hardware assembly.

![](https://fabricate.hackclub-assets.com/7277bef9d260ba0a2793edff916dc8c1943a532704aeeaba4e6954b2fb1807b1/image-png/Screenshot%202026-12-09%20162200.png)
![](https://fabricate.hackclub-assets.com/0d762014edf2e18f3a5efe32fc1d0c0306b16416411de79aba07a2cd9505f3e5/image-png/Screenshot%202026-12-09%20162207.png)
![](https://fabricate.hackclub-assets.com/a36399fe62589b8f33285926a2d8c6586693e17da0962618dce145114a1fd914/image-png/Screenshot%20%283876%29.png)
![](https://fabricate.hackclub-assets.com/acf739631f50962999a07e94a17b2c1bee5a5aa4703dc11f52131e646a36b2eb/image-png/Screenshot%20%283877%29.png)
![](https://fabricate.hackclub-assets.com/b6b7cd61cf612ed943e8d6544c53a24394afc419bea1098ab285389dc82a0152/image-png/Screenshot%20%283878%29.png)
![](https://fabricate.hackclub-assets.com/843f28d759243f70b4f6839cd362379eb62c95d90422e8d306ea591b264f3af5/image-png/Screenshot%20%283879%29.png)
![](https://fabricate.hackclub-assets.com/199938cab7af899c79e0896404c31d356d9d92041d28bf9ca2fc9b82141fd701/image-png/Screenshot%202026-12-09%20153428.png)
![](https://fabricate.hackclub-assets.com/441306a0987f348a421c36bcc3a956318578ce1a68f0793bd192028ad5b8e474/image-png/Screenshot%20%283861%29.png)

**Total time spent: 7h**
