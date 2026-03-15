RTL-to-GDSII Implementation of a 4-Bit Synchronous Counter (100 MHz)
---

This project demonstrates the complete RTL-to-GDSII physical design flow for a 4-bit synchronous counter implemented using Verilog and Cadence EDA tools.
The design was synthesized, physically implemented, and verified using industry-standard tools including Cadence Genus and Cadence Innovus.


---

Project Overview
---

A 4-bit synchronous counter was designed using Verilog HDL and implemented through a full RTL-to-GDSII backend design flow.

The design was constrained using an SDC (Synopsys Design Constraints) file specifying a 100 MHz clock along with realistic input and output timing constraints.

The physical design process included:

RTL synthesis

Gate-level netlist generation

Floorplanning

Standard cell placement

Clock-aware routing

Parasitic extraction

Physical verification


The final layout successfully passed Design Rule Checks (DRC) and completed the full RTL-to-GDSII implementation cycle.


---

Tools Used
---

Cadence Genus – RTL synthesis

Cadence Innovus – Physical design implementation

Verilog HDL – Digital design description

SDC (Synopsys Design Constraints) – Timing constraints specification

TCL scripting – Automation of synthesis flow



---

Design Flow
---

1. RTL Design

The synchronous counter was described using Verilog HDL, implementing sequential logic using flip-flops and combinational logic to generate the counting sequence.


---

2. RTL Synthesis

The Verilog design was synthesized using Cadence Genus.

A custom TCL script automated the synthesis flow by:

Reading RTL source files

Applying SDC timing constraints

Performing logic synthesis

Generating the gate-level netlist



---

3. Physical Design

The synthesized design was implemented in Cadence Innovus, where the following stages were performed:

Floorplanning

Standard cell placement

Multi-layer routing

Power distribution using VDD and VSS rails

Parasitic extraction

Physical verification



---

Design Snapshots

Gate-Level Schematic Generated via TCL-Based RTL Synthesis
---

(Gate Level Schematic Generated via TCL Based RTL Synthesis on Genus.jpeg)

Gate-level schematic of the 4-bit synchronous counter generated after RTL synthesis using Cadence Genus.

The synthesis flow was automated using a custom TCL script developed to read the RTL design, apply timing constraints, and perform logic synthesis. The Verilog design was mapped to standard cell components, including flip-flops and combinational logic, producing the gate-level implementation used for physical design.


---

Final Routed Layout of the 4-Bit Counter
---

(Final Routed Layout of 4-bit Counter with No DRC Violations.jpeg)

Final routed layout of the 4-bit synchronous counter implemented using Cadence Innovus.

The physical design flow included floorplanning, standard cell placement, and multi-layer routing, along with power distribution through VDD and VSS rails. The design successfully passed design rule checks (DRC) and represents the completed RTL-to-GDSII implementation of the counter.


---

Learning Outcomes
---

Through this project, I gained practical experience in:

RTL-to-GDSII physical design flow

Verilog-based sequential circuit design

Timing constraint specification using SDC

TCL-based automation of synthesis

Standard cell placement and routing

Layout verification and DRC validation
