# Analog VLSI Projects

A growing collection of analog integrated circuit design and simulation projects developed using **LTspice** for schematic capture and SPICE simulation. This repository covers circuits ranging from fundamental analog building blocks and operational amplifiers to transistor-level CMOS logic design and characterization.

The objective is to document a structured, bottom-up approach to analog IC design, starting from device-level modeling and progressing toward functional circuit blocks, with verification through DC and transient simulations.

## Design and Simulation Workflow

Every circuit in this repository follows a consistent design and simulation methodology:

### 1. Schematic Capture in LTspice
All circuits are designed in LTspice, which is used for schematic development and SPICE-compatible circuit representation.

### 2. Device Sizing and Model Integration
MOSFET-based circuits use explicit transistor dimensions (W/L ratios) and technology model files, including Level-3 MOSFET models and 130nm CMOS libraries, to study realistic switching and drive characteristics.

### 3. Block-Level Assembly and Simulation
After schematic development and model integration, circuits are simulated in LTspice to analyze:

- DC Operating Points
- Voltage Transfer Characteristics (VTC)
- Transient Time-Domain Responses

**Overall Flow:**

`Device Modeling → Schematic Capture → Netlist Generation → SPICE Simulation → Circuit Characterization`

## Repository Structure

```text
AnalogVLSIProjects/
│
├── 01_OpAmp_Circuits/
│   ├── Inverting_OpAmp
│   └── Non_Inverting_OpAmp
│
├── 02_CMOS_Logic_and_Characterization/
│   ├── CMOS_Inverter_VTC
│   ├── CMOS_NAND_Gate_130nm
│   └── CMOS_AND_Gate
│
├── 03_Analog_Building_Blocks/
│   └── RC_Low_Pass_Filter
│
└── models/
    └── ibm130.lib
```

## Circuit Summary

### 1. Op-Amp Circuits

**Inverting Operational Amplifier**
- Closed-loop gain: -2
- Feedback resistors: R1 = 1kΩ, R2 = 2kΩ
- Supply voltage: ±15V
- Input signal: 4V peak, 1kHz sine wave
- Verified 180° phase inversion.

**Non-Inverting Operational Amplifier**
- Closed-loop gain: +2
- Feedback resistors: R1 = 1kΩ, R2 = 1kΩ
- Supply voltage: ±15V
- Input signal: 2V peak, 1kHz sine wave
- Verified in-phase output response.

### 2. CMOS Logic and Characterization

**CMOS Inverter – Voltage Transfer Characteristics**
- DC transfer sweep: 0V to 5V
- Level-3 NMOS and PMOS models
- PMOS: W = 10µm, L = 400µm
- NMOS: W = 10µm, L = 100µm
- Analyzed switching behavior and voltage transfer characteristics.

**CMOS NAND Gate – 130nm**
- 4-transistor CMOS implementation.
- Transistor dimensions: W = 130nm, L = 130nm.
- Supply voltage: 1.2V.
- Implemented using CMOS pull-up and pull-down networks.

**CMOS AND Gate**
- 6-transistor implementation.
- Combines a 2-input CMOS NAND gate with an inverter stage.
- Supply voltage: 1.2V.
- Verified the logic functionality through transistor-level simulation.

### 3. Analog Building Blocks

**RC Low-Pass Filter**
- First-order passive low-pass filter.
- Designed using resistor and capacitor components.
- Verified frequency-dependent behavior through transient simulation.

## Tools and Technologies

- **LTspice** – Schematic capture and SPICE simulation.
- **SPICE Models** – Level-3 MOSFET models.
- **130nm CMOS Technology** – Transistor-level CMOS circuit implementation.
- **IBM 130nm Model Library** – Technology model integration.

## Project Objective

This repository serves as a practical learning portfolio focused on transistor-level circuit design, analog building blocks, CMOS circuit implementation, and SPICE-based circuit characterization.

It will continue to evolve with more advanced analog and mixed-signal circuit designs.
