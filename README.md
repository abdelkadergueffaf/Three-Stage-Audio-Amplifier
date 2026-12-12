# Three-Stage Class AB Audio Amplifier

A discrete-transistor audio amplifier designed to amplify a smartphone audio signal and drive an 8 Ω loudspeaker. The circuit was designed and simulated in LTspice, then assembled and tested as a hardware prototype.

This is an individual project covering analog circuit design, transistor amplification, simulation, hardware implementation and troubleshooting.

## Project Overview

The amplifier uses three stages:

1. A Common-Emitter voltage amplifier.
2. A second Common-Emitter voltage amplifier.
3. A complementary Class AB push-pull output stage, which provides the current required by the loudspeaker.

A potentiometer at the input provides manual volume control.

## Design Objectives

- Design a three-stage audio amplifier using discrete transistors.
- Use Common-Emitter stages for voltage amplification.
- Implement a complementary Class AB push-pull output stage.
- Drive an 8 Ω loudspeaker from a 12 V DC supply.
- Design and simulate the circuit in LTspice.
- Assemble and test the circuit in hardware.

## Specifications

| Parameter | Value |
|---|---|
| Topology | Three stages |
| Output stage | Class AB push-pull |
| Supply voltage | 12 V DC |
| Input source | Smartphone audio output |
| Smartphone output | About 2 Vpp at maximum volume (measured) |
| Load | 8 Ω loudspeaker |
| Target output power | 0.5 W (design target) |
| Simulation software | LTspice |

> The 0.5 W value is a design target, not a measured output power.

## Circuit Architecture

| Stage | Configuration | Transistors | Function |
|---|---|---|---|
| 1 | Common-Emitter | Q1: 2N2222 (NPN) | First voltage amplification |
| 2 | Common-Emitter | Q5: 2N2222 (NPN) | Additional voltage amplification and a second phase inversion |
| 3 | Class AB push-pull | Q2: BD139 (NPN), Q3: BD140 (PNP), Q4: BC547B (NPN) | Current drive for the loudspeaker. Q4 sets the bias of the output pair |

### Signal Phase

Each Common-Emitter stage inverts the signal by about 180°. The first stage inverts the input, and the second stage inverts it again. The signal entering the output stage therefore has the same phase as the input.

## Circuit Schematic

![Circuit schematic](circuit_schematic.png)

LTspice source file: [amplifier.asc](amplifier.asc)

## Simulation Results

### Input Waveform

![Input waveform](input_waveform.png)

### Output Waveform

![Output waveform](output_waveform.png)

## Hardware Implementation and Testing

The circuit was assembled on a breadboard and tested with a smartphone as the audio source and an 8 Ω loudspeaker. The smartphone output was measured with an oscilloscope (about 2 Vpp at maximum volume).

![Breadboard prototype](amplifier_complete.jpg)

Output voltage, output power, clipping behaviour and distortion have not been measured and documented yet.

## Demo

[Watch the demo video](demo.mp4)

## Components and Equipment

- 2 × 2N2222 NPN transistors
- 1 × BC547B NPN transistor
- 1 × BD139 NPN transistor
- 1 × BD140 PNP transistor
- 8 Ω loudspeaker
- Resistors and capacitors
- Volume-control potentiometer
- 12 V DC power supply
- Oscilloscope

## Skills Applied

- Analog electronics and discrete-transistor circuit design
- Common-Emitter and Class AB push-pull stages
- LTspice simulation
- Hardware assembly, testing and troubleshooting
- Oscilloscope measurements

## Author

Electrical Engineering student, National Institute of Electrical and Electronics Engineering (INELEC), Algeria.

Individual project: designed, simulated, assembled and tested by the author.
