---
title: "Prograde Microphone"
github: "https://github.com/arkaprava-droid/custom-prograde-mic"
description: "A custom USB microphone PCB built around an 16mm Large Diaphragm."
created_at: "2026-12-03"
total_time: "31h 42m"
---

# December 3, 2026: Planning board size according to encloure

**Date:** December 3, 2026 
 
**Time Spent:** 36 minutes

---

Measured the microphone enclosure, including its internal dimensions, mounting points, and available clearance. Based on these measurements, I determined the maximum PCB size and checked whether my current design would fit properly inside the enclosure.

---

![](https://fabricate.hackclub-assets.com/58dce6bcb05b9e30e84de949f5e0a6627ceb0051ef874dacbb149ee6d0b51397/image-jpeg/WhatsApp%20Image%202026-12-03%20at%202.59.55%20PM.jpeg)

**Total time spent: 36m**

# December 3, 2026: Component Selection

**Date:** December 3, 2026

**Time Spent:** ~1hr 30mins

---

I started by researching the main components for my custom USB microphone. My target was **`24-bit audio`** at **`48kHz`**, so after comparing different options, I decided to use a **modular design** with a dedicated **`PCM1808`** ADC and an **`STM32F4`** series microcontroller.

I also shortlisted the **`OPA1652`** for the microphone preamp, **`AP2112K-3.3`** for power regulation, and **`USBLC6-2SC6`** for USB protection. I chose these components based on their specifications and how practical they would be to assemble on my own.

---

![](https://fabricate.hackclub-assets.com/66c2d3316d90a753f400de2544f288d48c63d02b5ad1ec6ccb52e0f1f04c5326/image-jpeg/WhatsApp%20Image%202026-12-03%20at%202.59.53%20PM.jpeg)

**Total time spent: 1h 30m**

# December 4, 2026: Designing the USB Power & Analog Regulation Stage

**Date:** December 4, 2026

**Time Spent:** 2hr 36mins

---

Today I started working on the schematic in KiCad, beginning with the USB input and power supply section. I added the **`USBLC6-2SC6`** for ESD protection, a ferrite bead for filtering, and the **`AP2112K-3.3`** to generate the analog 3.3V rail.

While wiring the USB protection IC (**`USBLC6-2SC6`**), I caught an incorrect D+/D− pin assignment by checking its datasheet and fixed it before moving forward.

---

![](https://fabricate.hackclub-assets.com/f882495c14cbd41e2381beb29ed0f3835b0f979c2b43a78648456b4d33ff7821/image-png/Screenshot%202026-12-09%20235602.png)

**Total time spent: 2h 36m**

# December 5, 2026: STM32F401RBT6 and Audio Bridge

**Date:** December 5, 2026 (Entry 1)  

**Time Spent: ~3 hours**

---

Focused on the STM32F401RBT6 microcontroller section of the schematic. After checking the datasheet, I switched to the LQFP-64 package for easier soldering and extra GPIO pins.

I separated the analog and digital 3.3V power rails, corrected the VCAP capacitor value, and fixed the USB and SWD pin connections. I also added a 5-pin SWD programming header, a reset filter capacitor, and a 12 MHz external crystal with load capacitors for a more accurate clock.

By the end of the session, the main microcontroller connections were in place.

---

![](https://fabricate.hackclub-assets.com/734fa024d52a9c64962944cbf142fbd6e29fc7b0fdceed33a3489140fa505f08/image-png/Screenshot%20%283791%29.png)
![](https://fabricate.hackclub-assets.com/ae96d8a611c94e5a677a96aa3fd95cc3a4eda1216986bdd28149d65ff6ce69c4/image-png/Screenshot%20%283792%29.png)

**Total time spent: 3h**

# December 5, 2026: Integrating the PCM1808 Audio ADC with STM32

**Date:** December 5, 2026 (Entry 2)  

**Time Spent:** 2hr 30mins

---

### Work Done
Worked on connecting the **`PCM1808`** ADC to the **`STM32`** through the I²S interface. I checked the datasheets and TI's EVM schematic to understand the required audio signals and clock configuration.

I decided to use the STM32 as the I²S master so it can generate the audio clocks using its internal audio PLL. I also configured the PCM1808 for slave mode and 24-bit I²S output using 10kΩ pull-down resistors on its mode pins.

By the end of the session, the main digital audio connections and ADC settings were in place.

---

![](https://fabricate.hackclub-assets.com/86dd2e066a066c40ccdbcf4657263e05631c7ff0afd291e0d1f6ce056c9400b9/image-png/Screenshot%20%283793%29.png)

**Total time spent: 2h 30m**

# December 5, 2026: Designing the OPA1652 Preamp Stage

**Date:** December 5, 2026 (Entry 3)  
**Time Spent:** ~3 hours

---

### Work Done
Worked on the analog front-end of the microphone circuit using the OPA1652 dual op-amp. I adjusted its power supply to 5V after checking the datasheet and designed the microphone bias and 2.5V virtual ground circuits.

I also configured the preamp for approximately 21dB of gain and set up the unused op-amp channel as a buffer. Once the connections were complete, I organized the schematic in KiCad, assigned the required footprints, and ran ERC to identify and fix connection errors.

By the end of the session, the main analog section was complete and the schematic was nearly ready for PCB layout.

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

**Time Spent:** 24 minutes

---

### Work Done
Assigned footprints to the schematic components in KiCad, keeping manual soldering in mind. I chose mostly 0805 HandSolder footprints for the passive components and selected suitable packages for the STM32, PCM1808, OPA1652, and crystal.

I also assigned footprints for the USB input, ST-Link programming header, and microphone connection. I tried to choose practical footprints that would be easier to assemble with a regular soldering iron.

With the footprint assignments complete, the schematic was ready to be transferred to the PCB Editor.

---

![](https://fabricate.hackclub-assets.com/eed50f2649865094a00702d8c039d7f45af72b7d86351a21ca9c26772d862c3e/image-png/Screenshot%20%283808%29.png)

**Total time spent: 24m**

# December 7, 2026: PCB Outline & Footprint Re-assignment

**Date:** December 7, 2026  

**Time Spent:** ~1hr 42mins

---

### Work Done
Worked on the physical PCB design in KiCad. I created a custom trapezoidal board outline based on the microphone enclosure measurements and added two side notches for the mounting screws.

While checking the imported footprints, I found and corrected mismatches in the PCM1808 and OPA1652 packages.

I also upgraded the design from a 2-layer to a 4-layer PCB, with dedicated internal ground and power planes. This should make routing easier and help manage the different analog, digital, and power connections.

With the board outline and stackup ready, I was ready to move on to component placement.

---

![](https://fabricate.hackclub-assets.com/7158ab76191361386aa1591fda0b795bd8fda0331c94b393a81f7a7ee3142b0c/image-png/Screenshot%20%283822%29.png)
![](https://fabricate.hackclub-assets.com/7f2660a9bcd11d5766052763c07d70bef97e57ee87ab56e8eba5b34a094737bb/image-png/Screenshot%20%283823%29.png)
![](https://fabricate.hackclub-assets.com/da7586a238df09015652d4d914d8976f703983d515fb6a52e5329a3bd10a855d/image-png/Screenshot%20%283824%29.png)

**Total time spent: 1h 42m**

# December 7, 2026: Layout management

**Date:** December 7, 2026  

**Time Spent:** ~4 hours

---

Started working on the actual PCB layout today! I focused on placing the main components and keeping the power, digital, and analog sections properly separated.

I placed the USB and power regulation components along the bottom edge of the board to keep the power section organized.

While positioning the STM32F401RBT6, I ran into a space issue with the original HC-49 crystal footprint, so I decided to switch to a smaller SMD crystal.

I also arranged the MCU's decoupling capacitors close to its power pins. I considered rotating the STM32 by 45° to make more room, but eventually kept it at 0° for cleaner routing and better spacing.

The basic placement is now taking shape. I still need to work on the crystal positioning and fine-tune a few areas before moving on to routing.

---

![](https://fabricate.hackclub-assets.com/d5c9d232f1ca32bcc6498826480b26d57af5802ec632278237a75e7080754e18/image-png/Screenshot%20%283839%29.png)
![](https://fabricate.hackclub-assets.com/aaab4bc7809ddba53726fa1890728726775d27e7d2d4b3630523bf86a63a9540/image-png/Screenshot%202026-12-07%20213510.png)

**Total time spent: 4h**

# December 8, 2026: PCB Component Placement and Layout Refinement

**Date:** December 8, 2026  

**Time Spent:** ~5 hours 

---

Spent most of today arranging components in KiCad and getting the PCB ready for routing.

I focused on keeping the analog section (microphone input, OPA1652, and PCM1808) towards the top of the board, while placing the STM32 and USB circuitry towards the bottom to keep sensitive audio signals away from digital noise.

I also added two ground test points (`TP1` and `TP2`) near the analog and digital sections to make testing easier later.

The overall component placement is now complete, but I still need to check capacitor positions, clearances, and mounting hole spacing. I'll also review the I²S connections before starting the routing.

The board is finally starting to take shape, and I'm getting closer to the routing stage!

---

![](https://fabricate.hackclub-assets.com/67277e3e59bec86b27e5ba7cab7e3a3de028f96cdd6b86bc9aa17d41ac1b3202/image-png/Screenshot%20%283847%29.png)
![](https://fabricate.hackclub-assets.com/4c93d9b58fc73d1df8530f0d1bf8c015e73e13eae92ed2f4de6504ccf62a11d4/image-png/Screenshot%202026-12-08%20185413.png)

**Total time spent: 5h**

# December 9, 2026: Completing the PCB Routing

**Date:** December 9, 2026  

**Time Spent:** ~7 hours  

**Main Focus:** 4-layer PCB routing and DRC checks.

---

Today was a big milestone for the project - I finally completed the routing of the entire 4-layer PCB!

I started by setting up the net classes and routing the analog audio path first, keeping the microphone input, OPA1652, and PCM1808 connections as short as possible. After that, I completed the I²S connections between the PCM1808 and STM32, along with the remaining digital signals.

I also worked on power distribution using separate copper zones for the analog and digital supplies, while keeping a continuous GND plane on the second internal layer. Added some ground stitching vias as well to improve grounding across the board.

Once routing was finished, I ran KiCad's DRC and fixed a few issues, including ground connectivity, board edge clearance, silkscreen sizing, and isolated copper areas.

Overall, it took quite a bit of time, but seeing the entire board routed was really satisfying. The PCB is finally coming together, and I'm getting closer to the fabrication stage!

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

# December 28, 2026: Resubmit

I forgot to add the schematics and layout earlier, added them in my "Images" folder in my GitHub Repo. Also fixed the digikey 4pin connector to 5pin. Thanks to the reviwer. Udated the BOM. The project is finally good to go for review again! 😀

![](https://fabricate.hackclub-assets.com/870a89a64c5a24f7e76f058a33726a586d4485a70d93a1de88feb5c03a2f1503/image-png/Screenshot%202026-12-28%20085700.png)
![](https://fabricate.hackclub-assets.com/df6f1c6362de34cd8ffed2eb2c1e8fc9c40ae16003c74dbd41477c64e14bcf6f/image-png/Screenshot%202026-12-28%20085729.png)
![](https://fabricate.hackclub-assets.com/0ee7189216666a1550ed8b98546e7e07f0a5367b1e91dcdf88a01982b53a83ae/image-png/Screenshot%202026-12-28%20085844.png)

**Total time spent: 24m**
