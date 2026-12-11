# PDM G15: Power Distribution Module

> A 4-layer, KiCad-designed power distribution module for the **Arjuna EV UGM** Formula SAE electric car (Generation 15). A buck-boost converter conditions the battery supply, and ten protected, current-limited channels feed the car's low-voltage subsystems, all supervised by an STM32 over CAN.

![PDM G15 3D render](images/3d-top.png)

## Overview

The Power Distribution Module (PDM) takes the car's battery supply (`VBATT+`) through an input fuse and TVS protection, passes it through a **Renesas ISL81801 4-switch buck-boost converter**, and distributes the result to each subsystem through its own protection stage. A fault on one subsystem is isolated and does not take down the others. Every channel reports power-good and fault status to the microcontroller, and the microcontroller can reset each channel individually.

### Protected channels

Each channel has its own hierarchical schematic sheet, status LED and test points.

| Channel | Protection stage |
|---|---|
| `VCU`, `MCU`, `IMD`, `MC` (motor controller), `ACCINT`, `EM`, `TSMB` | **TI TPS259474L** integrated eFuse (7 channels) with adjustable current limit, UVLO/OVLO and power-good |
| `FAN`, `PUMP` | **TI TPS2492** hot-swap controller driving an external **onsemi NTMFS5C628NL** MOSFET |
| `PWRSTG & BSPD` | **TI TPS2492** hot-swap controller driving an external **AO4466** MOSFET |

## Design highlights

- **Buck-boost stage:** Renesas **ISL81801** controller, four onsemi NTMFS5C628NL power MOSFETs, a 10 µH inductor, S110FA/SS14 diodes, and input and output current shunts (2 mΩ and 1.5 mΩ) with Kelvin sensing. The output voltage is set by a feedback divider against the controller's 0.8 V reference, with a solder jumper for feedback selection.
- **Current and power monitoring:** two TI **INA226** I²C monitors with alert lines to the MCU.
- **Supervision:** **STM32F103C8** microcontroller with an **MCP23017** I/O expander and an **MCP2562** CAN transceiver (with NUP2105L CAN ESD protection) to read channel status and command per-channel resets.
- **Power for the electronics:** MP2315S step-down regulator, AMS1117-5.0 and XC6206 3.3 V linear regulators.
- **Input protection:** 18 V / 600 W TVS diode (SMBJ18A class), fuse holders and an LM393 comparator stage.
- **4-layer PCB** with about 430 footprints, a 108-line BOM and 40 test points for bring-up.
- **Production exports:** BOM, pick-and-place positions, designators, IPC netlist and an interactive HTML BOM.

The exact part numbers are in the schematic and in `ebom/PDM_G15_Key_EBOM_Mouser.xlsx`, a sourcing review that grouped the key parts and checked their Mouser availability.

## Buck-boost layout planning

Before routing the power stage I drew up a layer plan: separate VIN and VOUT copper, short switch-node copper, Kelvin-routed current sense and continuous ground planes. The drawings below are **concept artwork, not routed or DRC-verified**. They show the layout thinking behind the board and are not a copy of the final stack-up.

![Buck-boost layer plan](images/layer-overview.png)

## Repository contents

| Path | Contents |
|---|---|
| `hardware/` | KiCad project: top-level schematic, 10 channel sheets, buck-boost sheet, microcontroller sheet, PCB, libraries |
| `hardware/production/` | BOM, designators, positions, netlist and fabrication zip |
| `hardware/bom/` | Interactive HTML BOM |
| `hardware/layout-proposal/` | Layer-by-layer concept drawings for the buck-boost stage |
| `ebom/` | Key-component EBOM with sourcing notes |
| `images/` | 3D render and layer-plan overview |

## Tools

KiCad · `kicad-cli` (3D render) · Interactive HTML BOM · KiCad Fabrication Toolkit

## My role

Sole designer: architecture, schematic capture, component selection and BOM, PCB layout and production files. Designed for the team's G15 car to meet the competition rules and improve overall LV reliability.
