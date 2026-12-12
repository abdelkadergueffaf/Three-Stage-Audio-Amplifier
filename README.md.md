# Three-Stage Class AB Audio Amplifier

A discrete-transistor audio amplifier designed to amplify a smartphone audio signal and drive an **8 Ω loudspeaker**. The circuit was designed and simulated in **LTspice**, then assembled and tested as a hardware prototype.

This is an individual project covering analog circuit design, transistor amplification, simulation, hardware implementation, and troubleshooting.

## Project Overview

The amplifier uses three stages:

1. A **Common-Emitter voltage-amplifier stage**.
2. A second **Common-Emitter voltage-amplifier stage**.
3. A **complementary Class AB push-pull output stage** to provide the current required by the loudspeaker.

A potentiometer at the input provides manual volume control.

## Design Objectives

- Design a three-stage audio amplifier using discrete transistors.
- Use Common-Emitter stages for voltage amplification.
- Implement a complementary Class AB push-pull output stage.
- Drive an 8 Ω loudspeaker from a 12 V DC supply.
- Design and simulate the circuit in LTspice.
- Assemble and test the circuit in hardware.

## Specifications

| Parameter | Value / Status |
|---|---|
| Amplifier topology | Three stages |
| Output stage | Class AB push-pull |
| Supply voltage | 12 V DC |
| Input source | Smartphone audio output |
| Smartphone output | Approximately 2 Vpp at maximum volume (measured) |
| Load | 8 Ω loudspeaker |
| Target output power | 0.5 W (design target) |
| Design and simulation software | LTspice |

> **Measurement note:** The 0.5 W value is the design target, not a verified output-power measurement. Output voltage, output power, and distortion measurements have not yet been documented.

## Circuit Architecture

| Stage | Configuration | Transistors | Function |
|---|---|---|---|
| 1 | Common-Emitter | Q1 — 2N2222 (NPN) | First voltage-amplification stage. |
| 2 | Common-Emitter | Q5 — 2N2222 (NPN) | Provides additional voltage amplification and a second phase inversion. |
| 3 | Class AB push-pull | Q2 — BD139 (NPN), Q3 — BD140 (PNP), Q4 — BC547B (NPN) | Provides output-current drive for the loudspeaker. Q4 is used to set the bias of the output pair. |

### Signal phase

Each Common-Emitter stage produces an approximately **180° phase inversion**. The first stage inverts the input signal; the second stage inverts it again. Therefore, the signal at the output of the second voltage-amplifier stage has the same overall phase polarity as the original input signal, before it reaches the output stage.

## Circuit Schematic

![Circuit schematic](schematics/circuit_schematic.png)

The LTspice schematic source is available here: [`schematics/amplifier.asc`](schematics/amplifier.asc).

## Hardware Implementation and Testing

The circuit was assembled as a hardware prototype and tested using a smartphone as the audio source. The smartphone output was checked with an oscilloscope and measured at approximately **2 Vpp** at maximum phone volume.

The prototype was tested with an 8 Ω loudspeaker. However, the following amplifier performance measurements are not yet documented:

- Output voltage across the loudspeaker.
- Output power delivered to the load.
- Output waveform and clipping behavior at different input levels.
- Output distortion.

These results should be added when reliable measurements are available. No measured output-power or distortion result is claimed in this repository at this stage.

## Components and Equipment

### Semiconductor devices

- 2 × 2N2222 NPN transistors
- 1 × BC547B NPN transistor
- 1 × BD139 NPN transistor
- 1 × BD140 PNP transistor

### Other components and equipment

- 8 Ω loudspeaker
- Resistors and capacitors
- Input volume-control potentiometer
- 12 V DC power supply
- Oscilloscope
- LTspice for circuit design and simulation

## Tools and Skills Applied

- Analog electronics and discrete-transistor circuit design
- Common-Emitter amplifier stages
- Complementary Class AB push-pull output stage
- LTspice schematic design and simulation
- Hardware assembly and circuit testing
- Oscilloscope-based signal measurement
- Circuit troubleshooting

## Repository Structure

```text
.
├── README.md
├── schematics/
│   ├── circuit_schematic.png
│   └── amplifier.asc
└── images/
    ├── amplifier_complete.jpg
    └── amplifier_closeup.jpg
```

- `schematics/circuit_schematic.png` — circuit schematic image.
- `schematics/amplifier.asc` — LTspice source file.
- `images/amplifier_complete.jpg` — photograph of the complete hardware prototype.
- `images/amplifier_closeup.jpg` — close-up photograph of the assembled circuit.

## Author

Electrical Engineering student — National Institute of Electrical and Electronics Engineering (INELEC), Algeria.

**Project type:** Individual project — designed, simulated, assembled, and tested by the author.
