# Prograde Microphone 

I decided to build this project because my microphone is a bit moody ( it gets disconnected or not even get detected lol ). Jokes apart, my aim of this project was to achieve studio grade microphone quality by myself from scratch and electronics knowledge. It utilizes a 16 mm large-diaphragm microphone capsule. Also this is built under [FABRICATE](https://fabricate.hackclub.com/)

## Features

- **24-bit Audio resolution**
- **48 kHz Sample rate**

## Main components

| Component | Function |
|---|---|
| **OPA1652** | Dual op-amp for the microphone preamp and buffer |
| **PCM1808** | Converts the analog microphone signal into digital audio |
| **STM32F401RBT6** | Main microcontroller |
| **USBLC6-2SC6** | ESD protection |
| **AP2112K-3.3** | 2 seperated LDO(s), one for 3.3V analog supply and 3.3V Digital supply |
| **12 MHz crystal** | External clock for the STM32 |
| **16 mm microphone capsule** | Captures the sound |

## PCB design

First things I did was measure the microphone enclosure so I could design a board that would actually fit inside it. The PCM dimensions are 35.89 mm x 45.3 mm and 1.6mm thickness.

Grouped the microphone input, OPA1652, and PCM1808 towards the analog side of the board. The STM32 and USB input sit towards the digital side. Added ground test points for debugging later.

For routing, I started with the analog audio path and kept those connections short. After that, I routed the I²S lines and the remaining digital signals. The board also uses copper zones for power distribution, a continuous ground plane on the second internal layer, and ground-stitching vias to seperate any noise or any cross talk between analog and digital audio parts.

**3D Render:**
![3D Render](Images/custom-microphone.png)

**Schematic:**
![Schematic](Images/schematic.jpg)

**Layer 1:**
![F.Cu](Images/F.Cu.png)

**Layer 2:**
![In1.Cu](Images/In1.Cu.png)

**Layer 3:**
![In2.Cu](Images/In2.Cu.png)

**Layer 4:**
![B.Cu](Images/B.CU.png)

---
### **NOTE:**

- This is still a work in progress. The 24-bit / 48 kHz figures are design targets, not verified test results. I'll update this README as the PCB gets fabricated, assembled, and tested.
- Sorry for the confusion, no case is needed. I already have the enclosure to fit it in.
- I added 1 extra 0805 Metric smd components (first time hand solder)
- 100nF caps are sourced from another local website because digikey didn’t have it
