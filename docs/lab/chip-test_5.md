# Chip Test
This document explains the detailed test and evaluation results of a chip variant.

## Identity
| Team Name | Cell Name | Chip Count | Chip ID
| --- | --- | --- | --- |
| Symbelleuit (D17) | 1-Bit/2-input Digital Comparator 1x & 2x | 5 | 5 |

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
$P_{Q}=3.3V\times0.89522mA\approx2.954mW$

> The power is about 3 mW. Be aware that it takes account of the whole padframe, not just the single standard cell.

## ESD Diode Test
| Reference Pin | I/O Pin | Measured Voltage - Forward | Measured Voltage - Reverse |
| --- | --- | --- | --- |
| VSS | A | $0.7403V$ | $OPEN$ |
| VSS | B | $0.7411V$ | $OPEN$ |
| VSS | L_1x | $0.7469V$ | $1.5790V$ |
| VSS | E_1x | $0.7882V$ | $OPEN$ |
| VSS | G_1x | $0.7458V$ | $1.6085V$ |
| VSS | L_2x | $0.7421V$ | $OPEN$ |
| VSS | E_2x | $0.7415V$ | $1.5802V$ |
| VSS | G_2x | $0.7414V$ | $OPEN$ |
| VDD | A | $0.7495V$ | $OPEN$ |
| VDD | B | $0.7698V$ | $OPEN$ |
| VDD | L_1x | $0.7539V$ | $OPEN$ |
| VDD | E_1x | $0.7486V$ | $1.8355V$ |
| VDD | G_1x | $0.7735V$ | $OPEN$ |
| VDD | L_2x | $0.7476V$ | $1.8354V$ |
| VDD | E_2x | $0.7468V$ | $OPEN$ |
| VDD | G_2x | $0.7471V$ | $OPEN$ |

Additional notes:
1. When red port is on VDD and black port is on VSS, it is measured to be $OPEN$.
2. When red port is on VSS and black port is on VDD, it is measured to be $0.4412V$.

> **VSS as reference pin**: Red port is VSS and black port is I/O pin for forward measurement, while it is switched around for reverse measurement

> **VDD as reference pin**: Red port is I/O pin and black port is VDD for forward measurement, while it is switched around for reverse measurement

## Short Test
### VSS as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $746.3\Omega$ |
| B | $763.6\Omega$ |
| L_1x | $750.6\Omega$ |
| E_1x | $746.6\Omega$ |
| G_1x | $766.6\Omega$ |
| L_2x | $745.6\Omega$ |
| E_2x | $745.0\Omega$ |
| G_2x | $745.2\Omega$ |
| VDD | $443.4\Omega$ |

### VDD as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $OPEN$ |
| B | $OPEN$ |
| L_1x | $OPEN$ |
| E_1x | $1841.7\Omega$ |
| G_1x | $OPEN$ |
| L_2x | $1832.6\Omega$ |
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
| E_1x | $OPEN$ |
| G_1x | $1721.8\Omega$ |
| L_2x | $2257.3\Omega$ |
| E_2x | $1984.6\Omega$ |
| G_2x | $1712.4\Omega$ |

### E_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_1x | $OPEN$ |
| L_2x | $2027.6\Omega$ |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### G_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| L_2x | $2270.8\Omega$ |
| E_2x | $1997.6\Omega$ |
| G_2x | $1725.6\Omega$ |

### L_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### E_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_2x | $1982.4\Omega$ |

## Functional Test
### 1-Bit/2-input Digital Comparator 1x

| A | B | L_1x | E_1x | G_1x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | $1.163mV$ | $3.2913V$ | $0.879mV$ | Pass based on the provided truth table above |
| ~$0V$ | ~$3.3V$ | $3.2950V$ | $0.630mV$ | $0.603mV$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$0V$ | $0.936mV$ | $0.928mV$ | $3.2916V$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$3.3V$ | $0.645mV$ | $3.2937V$ | $0.631mV$ | Pass based on the provided truth table above |

> The digital comparator with 1x has passed the functional test.

### 1-Bit/2-input Digital Comparator 1x

| A | B | L_2x | E_2x | G_2x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | $3.2896V$ | $1.064mV$ | $1.044mV$ | Failed |
| ~$0V$ | ~$3.3V$ | $3.2948V$ | $3.2946V$ | $0.785mV$ | Failed |
| ~$3.3V$ | ~$0V$ | $3.2915V$ | $1.021mV$ | $1.018mV$ | Failed |
| ~$3.3V$ | ~$3.3V$ | $3.2937V$ | $3.2938V$ | $0.760mV$ | Failed |

> The analysis of the failed test on the digital comparator with 2x has been analyzed on `summary.md`