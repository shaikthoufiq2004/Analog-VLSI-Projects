#AnalogVLSIProjects

This repository is a growing collection of analog integrated circuit design and simulation work, built using LTspice for schematic capture and SPICE simulation. It spans circuits from foundational passive blocks and operational amplifiers to transistor-level CMOS logic and characterization.

The goal of this repository is to document a structured, from-the-ground-up approach to analog IC design: starting at the device and model level, building functional blocks, and verifying behavior through DC and transient simulations.

#DesignandSimulationWorkflow

Every circuit in this repository follows a consistent, bottom-up design methodology:

1. Schematic Capture in LTspice
All circuits begin in LTspice, used for building clean, SPICE-compatible schematic representations of each design.

2. Device Sizing and Model Integration
Rather than relying only on ideal blocks, MOSFET circuits are configured with explicit transistor dimensions (W/L ratios) and technology model files (such as Level-3 MOSFET models and 130nm CMOS libraries) to observe realistic switching and drive behavior.

3. Block-Level Assembly and Simulation
Once the circuit schematic and model directives are wired, the design is simulated in LTspice to extract DC operating points, Voltage Transfer Characteristics (VTC), and transient time-domain responses.

This flow (device/model setup -> schematic capture -> netlist generation -> simulation) is followed consistently across every project in this repository.

#RepositoryStructure

The repository is organized by circuit domain and design complexity, with shared model libraries separated for clarity:

- 01_OpAmp_Circuits: Inverting and Non-Inverting operational amplifier configurations using the OP07 model.
- 02_CMOS_Logic_and_Characterization: Transistor-level CMOS Inverter VTC, 130nm CMOS NAND gate, and CMOS AND gate.
- 03_Analog_Building_Blocks: Passive first-order RC Low-Pass Filter.
- models: Technology libraries and SPICE device model files (ibm130.lib).

#CircuitSummary

 1. Op-Amp Circuits (01_OpAmp_Circuits)
- Inverting Op-Amp: Closed-loop gain of -2 (R1 = 1k, R2 = 2k) with +/-15V supply, amplifying a 4V peak, 1kHz sine wave with 180-degree phase inversion.
- Non-Inverting Op-Amp: Closed-loop gain of +2 (R1 = 1k, R2 = 1k) with +/-15V supply, amplifying a 2V peak, 1kHz sine wave in phase.

 2. CMOS Logic and Characterization (02_CMOS_Logic_and_Characterization)
- CMOS Inverter VTC: DC transfer sweep from 0V to 5V using Level-3 PMOS (W=10u, L=400u) and NMOS (W=10u, L=100u) models to verify switching symmetry.
- CMOS NAND Gate (130nm): 4-transistor pull-up/pull-down network sized at W=130nm, L=130nm with a 1.2V supply.
- CMOS AND Gate: 6-transistor design combining a 2-input NAND stage with a CMOS inverter output stage at 1.2V.

 3. Analog Building Blocks (03_Analog_Building_Blocks)
- RC Low-Pass Filter: First-order passive low-pass filter verified through transient analysis.