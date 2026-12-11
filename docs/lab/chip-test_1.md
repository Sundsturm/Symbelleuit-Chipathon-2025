# Chip Test
This document explains the detailed test and evaluation results of a chip variant.

## Identity
| Team Name | Cell Name | Chip Count | Chip ID
| --- | --- | --- | --- |
| Symbelleuit (D17) | 1-Bit/2-input Digital Comparator 1x & 2x | 5 | 1 |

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

Truth Table:

| Condition | A (Input) | B (Input) | L: A\<B (Output) | E: A=B (Output) | G: A\>B (Output) |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 V | 0 V | 0 V | VDD | 0 V |
| 2 | 0 V | VDD | VDD | 0 V | 0 V |
| 3 | VDD | 0 V | 0 V | 0 V | VDD |
| 4 | VDD | VDD | 0 V | VDD | 0 V |

## Quiescent Power
$P_{Q}=3.3V\times1.01163mA\approx3.338mW$

> The power is about 3 mW. Be aware that it takes account of the whole padframe, not just the single standard cell.

## ESD Diode Test
| Reference Pin | I/O Pin | Measured Voltage - Forward | Measured Voltage - Reverse |
| --- | --- | --- | --- |
| VSS | A | $0.7418V$ | $OPEN$ |
| VSS | B | $0.7421V$ | $OPEN$ |
| VSS | L_1x | $0.7685V$ | $1.6087V$ |
| VSS | E_1x | $0.7452V$ | $OPEN$ |
| VSS | G_1x | $0.7634V$ | $1.5887V$ |
| VSS | L_2x | $0.7424V$ | $OPEN$ |
| VSS | E_2x | $0.7437V$ | $OPEN$ |
| VSS | G_2x | $0.7439V$ | $1.5872V$ |
| VDD | A | $0.7485V$ | $OPEN$ |
| VDD | B | $0.7482V$ | $OPEN$ |
| VDD | L_1x | $0.7745V$ | $OPEN$ |
| VDD | E_1x | $0.7523V$ | $1.8699V$ |
| VDD | G_1x | $0.7581V$ | $OPEN$ |
| VDD | L_2x | $0.7476V$ | $1.8605V$ |
| VDD | E_2x | $0.7482V$ | $OPEN$ |
| VDD | G_2x | $0.7472V$ | $OPEN$ |

Additional notes:
1. When red port is on VDD and black port is on VSS, it is measured to be $OPEN$.
2. When red port is on VSS and black port is on VDD, it is measured to be $0.4406V$.

> **VSS as reference pin**: Red port is VSS and black port is I/O pin for forward measurement, while it is switched around for reverse measurement

> **VDD as reference pin**: Red port is I/O pin and black port is VDD for forward measurement, while it is switched around for reverse measurement

## Short Test
### VSS as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $743.7\Omega$ |
| B | $743.9\Omega$ |
| L_1x | $762.4\Omega$ |
| E_1x | $749.1\Omega$ |
| G_1x | $747.5\Omega$ |
| L_2x | $743.9\Omega$ |
| E_2x | $744.5\Omega$ |
| G_2x | $744.3\Omega$ |
| VDD | $442.9\Omega$ |

### VDD as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $OPEN$ |
| B | $OPEN$ |
| L_1x | $OPEN$ |
| E_1x | $1864.8\Omega$ |
| G_1x | $OPEN$ |
| L_2x | $1853.8\Omega$ |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### A as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| B | $OPEN$ |
| L_1x | $OPEN$ |
| E_1x | $OPEN$ |
| G_1x | $OPEN$ |
| L_2x | $OPEN$ |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### B as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| L_1x | $OPEN$ |
| E_1x | $OPEN$ |
| G_1x | $OPEN$ |
| L_2x | $OPEN$ |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### L_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| E_1x | $2285.9\Omega$ |
| G_1x | $1724.6\Omega$ |
| L_2x | $2269.2\Omega$ |
| E_2x | $1996.4\Omega$ |
| G_2x | $1722.5\Omega$ |

### E_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_1x | $OPEN$ |
| L_2x | $2058.8\Omega$ |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### G_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| L_2x | $2268.5\Omega$ |
| E_2x | $1996.3\Omega$ |
| G_2x | $1727.5\Omega$ |

### L_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### E_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_2x | $OPEN$ |

## Functional Test
### 1-Bit/2-input Digital Comparator 1x

| A | B | L_1x | E_1x | G_1x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | $1.175mV$ | $3.2931V$ | $1.015mV$ | Pass based on the provided truth table above |
| ~$0V$ | ~$3.3V$ | $3.2952V$ | $0.805mV$ | $0.811mV$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$0V$ | $0.315mV$ | $1.025mV$ | $3.2947V$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$3.3V$ | $0.751mV$ | $3.2957V$ | $0.747mV$ | Pass based on the provided truth table above |

> The digital comparator with 1x has passed the functional test.

### 1-Bit/2-input Digital Comparator 1x

| A | B | L_2x | E_2x | G_2x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | $3.2939V$ | $1.174mV$ | $1.222mV$ | Failed |
| ~$0V$ | ~$3.3V$ | $3.2949V$ | $3.2952V$ | $0.934mV$ | Failed |
| ~$3.3V$ | ~$0V$ | $3.2941V$ | $1.166mV$ | $1.180mV$ | Failed |
| ~$3.3V$ | ~$3.3V$ | $3.2955V$ | $3.2958V$ | $0.914mV$ | Failed |

> The analysis of the failed test on the digital comparator with 2x has been analyzed on `summary.md`