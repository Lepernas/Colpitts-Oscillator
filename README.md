# Single-Transistor Colpitts Oscillator (2N3904)

![Status](https://img.shields.io/badge/Status-Tested-24766b)
![Hardware](https://img.shields.io/badge/Hardware-Perfboard-285585)
![Measured frequency](https://img.shields.io/badge/Measured-1.217%20MHz-086a85)

I built this **12 V Colpitts oscillator** on perfboard using a single 2N3904 transistor. On the oscilloscope, I observed a **stable sine wave at 1.217 MHz**. The measured frequency was about **8.2% above** the 1.125 MHz resonance calculated from the nominal tank values.

---

## 📸 Prototype Showcase

<p align="center">
  <img src="prototype-front.webp" alt="Completed board with the 2N3904 at the center and the supply and output headers at the bottom" width="47%">
  <img src="prototype-back.webp" alt="Rear view of the completed board showing the solder joints and red jumper wires" width="48.6%">
</p>

*Left — component side. Right — solder side. The output header is on the left in the solder-side view.*

## 📐 Circuit Schematic

<p align="center">
  <img src="schematic.svg" alt="Common-emitter Colpitts oscillator with a grounded C1–C2 junction and feedback through C3" width="900">
</p>

**Feedback path.** Q1 drives the top of the tank. The junction of C1 and C2 is grounded, so the two ends of L1 swing in opposite directions around ground near resonance. J1 and C3 feed the lower end of L1 back to the base. The common-emitter stage supplies the second phase inversion.

**Bias and output.** R1 and R2 set the base bias. C4 bypasses R4 at the operating frequency while R3 remains in the AC emitter path. L2 supplies collector current, and C5 blocks the collector DC voltage from reaching the 1 kΩ load.

## ⚡ Technical Specifications

| Parameter | Value |
| :--- | :--- |
| Supply | 12 V DC |
| Active device | 2N3904 NPN, common emitter |
| Equivalent tank capacitance | 2.0 nF |
| Calculated resonance | 1.125 MHz at 10 µH |
| Measured frequency | **1.217 MHz** |
| Output waveform | Stable sine wave |
| Ideal feedback magnitude | 0.10 |
| Output | AC-coupled, 1 kΩ load |

### Resonant frequency

The two tank capacitors form a series combination across L1.

$$
C_{eq} = \frac{C_1 C_2}{C_1+C_2} = \frac{2.2 \times 22}{2.2+22}\,\mathrm{nF} = 2.0\,\mathrm{nF}
$$

$$
f_0 = \frac{1}{2\pi\sqrt{L_1 C_{eq}}} \approx 1.125\,\mathrm{MHz}
$$

The ideal divider returns about one tenth of the collector signal because $C_1/C_2 = 0.1$. That gives a nominal sustaining gain of 10. Startup requires loop gain above unity at the correct phase. Tank losses and loading affect the actual gain required.

## 🔧 Component List (BOM)

| Reference | Value or part | Function |
| :--- | :--- | :--- |
| Q1 | 2N3904 | Common-emitter amplifier |
| R1, R2 | 8.2 kΩ, 2.7 kΩ | Base bias divider |
| R3 | 22 Ω | Unbypassed emitter resistance |
| R4 | 470 Ω | DC emitter stabilization |
| R5 | 1 kΩ | Output load |
| C1, C2 | 2.2 nF, 22 nF | Tank and capacitive feedback divider |
| C3 | 47 nF | Feedback coupling |
| C4 | 100 nF | Emitter bypass across R4 |
| C5 | 47 nF | Output coupling |
| L1 | 10 µH nominal | Tank inductor |
| L2 | 1–3 mH design range | RF choke |
| J1 | Insulated wire | Feedback jumper |
| Hardware | Perfboard, two 2-pin headers, hookup wire | Assembly and test connections |

## 🛠️ Assembly & Board Connections

The two headers share a common ground. In the solder-side photo, the output is on the left and the supply is on the right. All jumpers use red insulation, including the ground connections.

| Header | Inner pin | Pin nearest the board edge |
| :--- | :--- | :--- |
| 22 — Oscilloscope | B22 · Signal after C5 | A22 · Probe ground |
| 01 — Power | B01 · +12 V | A01 · Supply return |

## 🔬 Testing & Verification

Before powering the board, I checked continuity between the two ground pins and verified that the supply rails were free of shorts. The resistance across the output header was approximately 1 kΩ, consistent with R5.

The oscilloscope showed a stable sinusoidal output during testing. The table compares the nominal LC calculation with the observed frequency.

| Quantity | Nominal LC model | Measured result |
| :--- | ---: | ---: |
| Frequency | 1.125 MHz | **1.217 MHz** |
| Period calculated from frequency | 0.889 µs | 0.822 µs |

The measured frequency was about **92 kHz higher** than predicted. The calculation assumes a 10 µH inductor and 2.0 nF of equivalent capacitance. Component tolerances and loading can shift the oscillation frequency. The frequency reading alone cannot identify the cause of the difference.

---

*Author: Halil Alperen Nisevci*
