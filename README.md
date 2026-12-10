# MOSFET-Controlled Buzzer PCB

## Overview

A compact PCB designed in KiCad to control a 5 V electromagnetic buzzer using a 3.3 V GPIO signal. This project explores MOSFET switching, inductive protection, power decoupling, parasitic effects, and PCB layout.

## PCB Specifications

| Parameter | Specification |
|---|---|
| Dimensions | 30 × 30 mm |
| Layers | 2 |
| Board thickness | 1.6 mm |
| Copper thickness | 1 oz (35 µm) |
| Supply voltage | 5 V |
| GPIO voltage | 3.3 V |
| Nominal buzzer current | 80 mA |
| Software | KiCad |

## Components and Design Reasoning

| Component | Value | Purpose |
|---|---|---|
| NMOS | AO3400A | Low-side electronic switch |
| Buzzer | 5 V, 80 mA | Electromagnetic load |
| Gate resistor | 1 kΩ | Limits gate charging current |
| Pull-down resistor | 100 kΩ | Prevents floating gate activation |
| Flyback diode | SS14 | Protects against inductive voltage spikes |
| Ceramic capacitor | 100 nF | High-frequency decoupling |
| Bulk capacitor | 100 µF | Energy storage and supply stabilization |
| Connector | 3-pin, 2.54 mm | 5 V, GPIO, and GND |

## Design Calculations

### 1. MOSFET Switching

The MOSFET source is grounded to maintain a sufficient gate-to-source voltage.

$$V_{GS}=V_G-V_S\approx3.3\text{ V}$$

The MOSFET operates in cutoff when OFF and triode when fully ON.

$$V_{DS}<V_{GS}-V_{TH}$$

Assuming an on-state resistance of 50 mΩ:

$$V_{DS}=I_DR_{DS(on)}=(0.08)(0.05)=4\text{ mV}$$

$$P=I_D^2R_{DS(on)}=0.32\text{ mW}$$

### 2. Gate Resistor

The MOSFET gate behaves capacitively. A series resistor limits its initial charging current.

Using an assumed GPIO current limit of 4 mA:

$$R_{min}=\frac{3.3}{0.004}=825\ \Omega$$

A standard 1 kΩ resistor was selected.

$$I_G=\frac{3.3}{1000}=3.3\text{ mA}$$

Increasing gate resistance slows switching:

$$\tau\approx R_GC_G$$

### 3. Pull-Down Resistor

A 100 kΩ resistor discharges the gate when the GPIO enters a high-impedance state, preventing unintended activation.

$$V_G=3.3\frac{100000}{101000}=3.267\text{ V}$$

A large pull-down resistance minimizes unnecessary current consumption while maintaining sufficient gate voltage.

### 4. Flyback Diode

An inductor resists sudden changes in current.

$$V_L=L\frac{di}{dt}$$

$$E_L=\frac{1}{2}LI^2$$

The flyback diode provides an alternative current path when the MOSFET switches OFF.

- Cathode: +5 V
- Anode: MOSFET drain

### 5. Decoupling Capacitors

Both capacitors are connected in parallel between 5 V and ground.

$$E_C=\frac{1}{2}CV^2$$

| Capacitance | Stored energy at 5 V |
|---|---|
| 100 nF | 1.25 µJ |
| 100 µF | 1.25 mJ |

The ceramic capacitor suppresses fast disturbances, while the bulk capacitor supports longer transient current demands.

### 6. Parasitics and Self-Resonance

Real capacitors contain equivalent series resistance (ESR) and equivalent series inductance (ESL).

$$X_C=\frac{1}{2\pi fC}$$

$$X_L=2\pi fL$$

$$f_{SRF}=\frac{1}{2\pi\sqrt{LC}}$$

Assuming a parasitic inductance of 1 nH:

| Capacitance | Self-resonant frequency |
|---|---|
| 100 nF | 15.9 MHz |
| 1 nF | 159 MHz |
| 10 pF | 1.59 GHz |

Below resonance, the component behaves capacitively. Above resonance, it behaves inductively.

Increasing parasitic inductance decreases the self-resonant frequency, demonstrating the importance of PCB routing in RF applications.

## PCB Layout Considerations

- Short traces to minimize parasitic inductance.
- Decoupling capacitors positioned near the load.
- Flyback diode positioned near the buzzer.
- Bottom copper layer primarily dedicated to ground.
- 0805 passive footprints for ease of assembly.
- Footprints selected according to package dimensions and pin assignments.

## Results and Learning Outcomes

- Completed the buzzer driver PCB design in KiCad.
- Developed an understanding of MOSFET operating regions and GPIO-controlled switching.
- Applied inductive protection and power decoupling techniques.
- Explored capacitor self-resonance and PCB parasitics.
- Developed foundational PCB design skills applicable to future RF, photonic, and quantum hardware projects.

*Calculated values are based on nominal design parameters and illustrative component models, rather than laboratory measurements.*

### My Engineering Motto

Starting today and continuing through the end of winter break, I will develop a series of engineering projects, each progressively more challenging than the last. As a project-based learner, my goal for this GitHub repository is not simply to complete increasingly complex projects, but to develop genuine fluency in every skill I acquire. I strive not merely to know how something works, but to understand why it works.

Above all, I thank God for the continued privilege of learning, exploring, and becoming a better engineer each day. May curiosity, perseverance, and humility guide me throughout this journey.

Amen.
