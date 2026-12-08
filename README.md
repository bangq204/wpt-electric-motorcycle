# wpt-electric-motorcycle
Simulation, design improvement and prototype of a wireless charging system for e-motorcycles (STM32, custom PCB, SolidWorks)
⚡ Wireless Power Transfer (WPT) for Electric Motorcycles
Simulation, Design Improvement, Hardware Prototype (STM32 + Custom PCB + SolidWorks)

Show Image Show Image Show Image Show Image Show Image

Research project on simulating and improving the design of an inductive wireless charging system for electric motorcycles: coil optimization, resonant compensation, power electronics, STM32 control firmware, and mechanical integration.

<!-- Thay bằng ảnh/GIF demo thật: ảnh hệ thống hoàn chỉnh, GIF đang sạc -->

Demo

1. Overview
Item	Value
Application	Electric motorcycle / e-scooter battery charging
Topology	Series-Series (SS) resonant compensation (update if different)
Operating frequency	[e.g. 85 kHz]
Rated output power	[e.g. 300 W / 1 kW]
Battery	[e.g. 48 V / 60 V Li-ion]
Air gap	[e.g. 60-120 mm]
Peak efficiency	[simulated xx % / measured xx %]
MCU	STM32[F103 / G431 / F407]

Problem: Plug-in charging of e-motorcycles is inconvenient (wear on connectors, weather exposure, user forgetting to plug in). Wireless charging suffers from low efficiency under misalignment and large air gap.

Goal: Design, simulate and prototype a WPT system that keeps high efficiency under realistic misalignment, with closed-loop control and safety protections.

Contributions / Improvements

[ ] Improved coil geometry (e.g. DD / rectangular / circular + ferrite layout) → coupling coefficient k increased from [x] to [y]
[ ] Compensation tuning to reduce sensitivity to misalignment
[ ] STM32 closed-loop control (frequency / phase-shift / duty) with CC-CV charging
[ ] Protection: OVP, OCP, OTP, foreign object detection (FOD)
[ ] Mechanical design for mounting on the vehicle (SolidWorks)
2. System Architecture
AC 220V → PFC/Rectifier → DC Link → Full-bridge Inverter → Tx Compensation + Tx Coil
                                                                   ║ (air gap)
Battery ← DC-DC / BMS ← Rectifier ← Rx Compensation + Rx Coil ═════╝
                 ▲
        STM32 (PWM, ADC, protection, communication)

Add your block diagram: docs/images/block_diagram.png

3. Theory & Design Calculations

Full derivations: docs/calculations/ (MATLAB scripts + PDF/Jupyter notebook).

Resonance condition

$$f_0=\frac{1}{2\pi\sqrt{L C}} \quad\Rightarrow\quad C=\frac{1}{(2\pi f_0)^2 L}$$

Coupling coefficient

$$k=\frac{M}{\sqrt{L_1 L_2}}$$

SS topology at resonance: reflected impedance and efficiency

$$Z_{ref}=\frac{(\omega M)^2}{R_2+R_L},\qquad
\eta=\frac{(\omega M)^2 R_L}{(R_2+R_L)\left[R_1(R_2+R_L)+(\omega M)^2\right]}$$

Design table (fill with your values)

Parameter	Symbol	Value
Tx / Rx self-inductance	L1 / L2	[µH]
Mutual inductance	M	[µH]
Coupling coefficient	k	[ ]
Compensation capacitors	C1 / C2	[nF]
Coil resistance (AC)	R1 / R2	[mΩ]
Quality factor	Q1 / Q2	[ ]
4. Simulation
Domain	Tool	Folder	Result
Coil FEM (L, M, k, B-field)	[Ansys Maxwell / COMSOL / FEMM]	simulation/fem/	[k vs. misalignment plot]
Circuit-level	[LTspice / PLECS / Simulink]	simulation/circuit/	[waveforms, η]
System-level + control	MATLAB/Simulink	simulation/system/	[CC-CV response]
EMF / safety check	[tool]	simulation/emf/	[compare with ICNIRP]

Key plots to include (save to docs/images/):

Efficiency vs. air gap
Efficiency vs. lateral misalignment (before / after improvement)
Inverter output voltage/current & resonance waveforms
Magnetic flux density distribution

Before vs. After improvement

Metric	Baseline	Improved
k @ nominal gap	[ ]	[ ]
η @ nominal alignment	[ ] %	[ ] %
η @ 30 % misalignment	[ ] %	[ ] %
5. Hardware: PCB

Folder: hardware/pcb/ ( [KiCad / Altium / EasyEDA] )

Power stage: full-bridge inverter ([MOSFET / GaN] + gate drivers [e.g. UCC21520 / IR2110])
Sensing: Tx/Rx current (shunt / Hall), DC-link & battery voltage, temperature (NTC)
Control board: STM32 + isolated supply + debug header (SWD) + comms ([UART / CAN / BLE])
Layout notes: [loop area minimization, creepage/clearance, thermal vias, ground strategy]

Deliverables in repo: schematic PDF, Gerber, BOM (.csv), 3D render, assembly photos.

PCB

6. Firmware (STM32)

Folder: firmware/ · IDE: STM32CubeIDE · HAL/LL

High-resolution timer / advanced timer for full-bridge PWM with dead-time
ADC + DMA for current/voltage sampling
Control loop: [frequency tracking / phase-shift / PI CC-CV]
State machine: IDLE → DETECT → PRECHARGE → CC → CV → DONE / FAULT
Protections: OCP, OVP, OTP, communication timeout, FOD
firmware/
├── Core/Src, Core/Inc     # application code
├── Drivers/               # HAL (or add as submodule)
├── docs/                  # state machine, pin map
└── *.ioc                  # CubeMX config

Build & flash

Open firmware/ in STM32CubeIDE
Build (Ctrl+B), flash via ST-Link
7. Mechanical Design (SolidWorks)

Folder: mechanical/

Tx pad enclosure (parking-spot side) and Rx coil mounting bracket (under vehicle)
Ferrite shielding & aluminum back-plate placement
Tolerance study for air gap and alignment guide
Files: .SLDPRT, .SLDASM, drawings .PDF, neutral formats .STEP for anyone without SolidWorks

CAD

8. Results & Validation
Test	Condition	Result
Efficiency	nominal gap, aligned	[ ] %
Efficiency	misalignment [ ] mm	[ ] %
Thermal	full load [ ] min	max [ ] °C
Charging profile	CC-CV	[plot]

Compare simulation vs. experiment and discuss the error sources.

9. Repository Structure
.
├── README.md
├── docs/                 # calculations, images, report, references
├── simulation/           # fem / circuit / system
├── hardware/             # pcb (sch, gerber, bom)
├── firmware/             # STM32 project
├── mechanical/           # SolidWorks + STEP + drawings
├── LICENSE
└── .gitignore
10. Roadmap
[ ] Bidirectional communication Tx ↔ Rx
[ ] Foreign object & living object detection
[ ] Dynamic alignment assistance
[ ] Higher power level / multi-coil pad
11. References
SAE J2954: Wireless Power Transfer for Light-Duty Plug-in/Electric Vehicles
ICNIRP Guidelines for limiting exposure to time-varying electric and magnetic fields
[Add papers you used, in IEEE format]
12. Author

[Your Name] · [University / Company] · [email] · [LinkedIn]

License

MIT. See LICENSE.
