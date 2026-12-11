# Lab Procedures
This document explains chip testing and chip evaluation procedures. The detailed result of each chip variant can be seen from `chip-test_*.md`. The summary of all chip variant test and evaluation results can be seen on `summary.md`.

## Identity 
| Team Name | Cell Name | Chip Count
| --- | --- | --- |
| Symbelleuit (D17) | 1-Bit/2-input Digital Comparator 1x & 2x | 5 |

Pin List:
- 26 (QFP-64 Chip) | 51 (Padframe): VSS
- 27 (QFP-64 Chip) | 50 (Padframe): VDD
- 28 (QFP-64 Chip) | 49 (Padframe): G (A>B)_1x
- 29 (QFP-64 Chip) | 48 (Padframe): E (A=B)_1x
- 30 (QFP-64 Chip) | 47 (Padframe): L (A<B)_1x
- 31 (QFP-64 Chip) | 46 (Padframe): B
- 32 (QFP-64 Chip) | 45 (Padframe): A
- 46 (QFP-64 Chip) | 20 (Padframe): L (A<B)_2x
- 47 (QFP-64 Chip) | 21 (Padframe): E (A=B)_2x
- 48 (QFP-64 Chip) | 22 (Padframe): G (A>B)_2x

## Testing Equipments & Tools
![All Available Testing Equipments](./fig/)

| Equipment/Tools | Qty | Unit |
| --- | --- | --- |
| RIGOL DP832: Programmable DC Power Supply | 2 | Set |
| RIGOL DG822 Pro: Signal Generator | 4 | Set |
| RIGOL DG1022 Z: Signal Generator | 1 | Set |
| RIGOL DS1202 Z-E: Oscilloscope | 2 | Set |
| RIGOL Benchtop Digital Multimeter (DMM) | 1 | Set |
| QFP-64/LQFP-64/TQFP-64 Burning Socket (Syalis Electrical) | 1 | Set |
| Cables (Banana Plug-Alligator Clip, BNC-Banana Plug, Jumper Cables) | 1 | Set |

> **Current condition:** All of the testing procedures written in this document only utilize RIGOL DP832, DMM, and the cables.

> The chip packaging is QFP-64 so the burning socket is needed to "extend" the chip's leads to a prototype or probe-able pins by certain cables, such as jumper cables. 

> To be tested: QFP-64 Chip

## Procedures
- ESD Diode Test
- Short/Buzzer Test
- Quiescent Power Measurement
- Truth Table/Functional Test

### Chip Placement on the Burning Socket
Please this figure below to place the QFP-64 chip with correct orientation of the burning socket.

Equipment:
- QFP-64/LQFP-64/TQFP-64 Burning Socket
- QFP-64 Chip
- Jumper Cables

Procedure:
1. Prepare the burning socket
2. Press down on the capsule of the burning socket
3. While the capsule is pressed, align the top-left corner arrow of the QFP-64 chip with the arrow on the burning socket then insert the QFP-64 chip
    - The pin order of the QFP-64 chip will follow the pin order of the burning socket
4. Attach jumper cables, mainly female-to-male jumper cables, to the corresponding pins based on the pin list

### ESD Diode Test
Equipment:
- RIGOL Benchtop Digital Multimeter (DMM)
- A Banana Plug-Alligator Clip with Red and Black Color

![../figures/Symbelleuit_Chipathon-2025_ESD-Diode.drawio.png][ESD Diode Test Procedure]

Procedure:
1. Setup your DMM with the right color connectivity (Red input header to red port with "V/$\Omega$/Buzzer", black input header to ground port) and change the operating mode to diode mode
2. Measure the diode's voltages based on the figure above
3. To check the forward voltage (Forward-biased), please attach the red output header to diode's anode and the black output header to diode's cathode
    - Ideally, the measured diode voltage will be ~0.7 V for silicon diode
    - If the result isn't as expected, e.g. OPEN/OL for open diode or 0V for a shorted diode, the diode may be defective
4. To check the reverse voltage (Reverse-biased), please attach the red output header to diode's cathode and the black output header to diode's anode
    - Ideally, the measured voltage will be OL/OPEN
    - If the result isn't as expected, e.g. 0V for shorted diode or high voltage drop (1.6 - 2.3 V) for leaky diode, the diode may be defective
5. Check each forward voltage and reverse voltage between I/O pins and power rails (VDD & VSS)

### Short/Buzzer Test
Equipment:
- RIGOL Benchtop Digital Multimeter (DMM)

Procedure:
1. Setup your DMM with the right color connectivity (Red input header to red port with "V/$\Omega$/Buzzer", black input header to ground port) and change the operating mode to buzzer mode
2. Attach the red/black output header to one pin and the other output header to another pin
    - If the DMM's buzzing, those pins are shorted and the short resistance will be shown on the screen
    - If the DMM isn't buzzing, those pins aren't shorted and take notes on the shown resistance
3. Repeat the second step for every combination of I/O pins and power rails

### Functional Test
Please use this truth table of the digital comparator to check its functionality.

| Condition | A (Input) | B (Input) | L: A\<B (Output) | E: A=B (Output) | G: A\>B (Output) |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 V | 0 V | 0 V | VDD | 0 V |
| 2 | 0 V | VDD | VDD | 0 V | 0 V |
| 3 | VDD | 0 V | 0 V | 0 V | VDD |
| 4 | VDD | VDD | 0 V | VDD | 0 V |

Equipment:
- RIGOL Benchtop Digital Multimeter (DMM)
- RIGOL DP832: Programmable DC Power Supply
- A Banana Plug-Alligator Clip with Red and Black Color

Procedure:

