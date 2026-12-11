# Chip Test
This document explains the detailed test and evaluation results of a chip variant.

## Identity
| Team Name | Cell Name | Chip Count | Chip ID
| --- | --- | --- | --- |
| Symbelleuit (D17) | 1-Bit/2-input Digital Comparator 1x & 2x | 5 | 4 |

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
$P_{Q}=3.3V\times1.00655mA\approx3.322mW$

> The power is about 3 mW. Be aware that it takes account of the whole padframe, not just the single standard cell.

## ESD Diode Test
| Reference Pin | I/O Pin | Measured Voltage - Forward | Measured Voltage - Reverse |
| --- | --- | --- | --- |
| VSS | A | $0.7450V$ | $OPEN$ |
| VSS | B | $0.8014V$ | $OPEN$ |
| VSS | L_1x | $0.7448V$ | $1.5843V$ |
| VSS | E_1x | $0.8604V$ | $OPEN$ |
| VSS | G_1x | $0.7584V$ | $1.7516V$ |
| VSS | L_2x | $0.7417V$ | $OPEN$ |
| VSS | E_2x | $0.7492V$ | $OPEN$ |
| VSS | G_2x | $0.7515V$ | $1.5801V$ |
| VDD | A | $0.7452V$ | $OPEN$ |
| VDD | B | $0.7829V$ | $OPEN$ |
| VDD | L_1x | $0.7524V$ | $OPEN$ |
| VDD | E_1x | $0.7477V$ | $1.8282V$ |
| VDD | G_1x | $0.8152V$ | $OPEN$ |
| VDD | L_2x | $0.7443V$ | $1.8341V$ |
| VDD | E_2x | $0.7566V$ | $OPEN$ |
| VDD | G_2x | $0.7495V$ | $OPEN$ |

Additional notes:
1. When red port is on VDD and black port is on VSS, it is measured to be $OPEN$.
2. When red port is on VSS and black port is on VDD, it is measured to be $0.4448V$.

> **VSS as reference pin**: Red port is VSS and black port is I/O pin for forward measurement, while it is switched around for reverse measurement

> **VDD as reference pin**: Red port is I/O pin and black port is VDD for forward measurement, while it is switched around for reverse measurement

## Short Test
### VSS as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $746.1\Omega$ |
| B | $756.1\Omega$ |
| L_1x | $753.6\Omega$ |
| E_1x | $763.7\Omega$ |
| G_1x | $776.4\Omega$ |
| L_2x | $745.6\Omega$ |
| E_2x | $751.1\Omega$ |
| G_2x | $750.8\Omega$ |
| VDD | $479.3\Omega$ |

### VDD as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $OPEN$ |
| B | $OPEN$ |
| L_1x | $OPEN$ |
| E_1x | $1829.4\Omega$ |
| G_1x | $OPEN$ |
| L_2x | $1822.6\Omega$ |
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
| E_1x | $2261.7\Omega$ |
| G_1x | $1729.3\Omega$ |
| L_2x | $2302.5\Omega$ |
| E_2x | $1998.7\Omega$ |
| G_2x | $1725.7\Omega$ |

### E_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_1x | $OPEN$ |
| L_2x | $2004.7\Omega$ |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### G_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| L_2x | $2254.7\Omega$ |
| E_2x | $1990.7\Omega$ |
| G_2x | $1742.7\Omega$ |

### L_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| E_2x | $2135.4$ |
| G_2x | $2256.6$ |

### E_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_2x | $OPEN$ |

## Functional Test
### 1-Bit/2-input Digital Comparator 1x

| A | B | L_1x | E_1x | G_1x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | $5.682mV$ | $3.2953V$ | $5.162mV$ | Pass based on the provided truth table above |
| ~$0V$ | ~$3.3V$ | $3.2962V$ | $3.716mV$ | $3.809mV$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$0V$ | $4.105mV$ | $4.375mV$ | $3.2955V$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$3.3V$ | $2.690mV$ | $3.2961V$ | $2.993mV$ | Pass based on the provided truth table above |

> The digital comparator with 1x has passed the functional test.

### 1-Bit/2-input Digital Comparator 1x

| A | B | L_2x | E_2x | G_2x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | $3.2952V$ | $5.852mV$ | $5.228mV$ | Not passed |
| ~$0V$ | ~$3.3V$ | $3.2961V$ | $3.2961V$ | $3.679mV$ | Not passed |
| ~$3.3V$ | ~$0V$ | $3.2953V$ | $3.913mV$ | $4.125mV$ | Not passed |
| ~$3.3V$ | ~$3.3V$ | $3.2960V$ | $3.2959V$ | $3.043mV$ | Not passed |

> The analysis of the failed test on the digital comparator with 2x has been analyzed on `summary.md`