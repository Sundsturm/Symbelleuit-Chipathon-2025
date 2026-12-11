# Chip Test
This document explains the detailed test and evaluation results of a chip variant.

## Identity
| Team Name | Cell Name | Chip Count | Chip ID
| --- | --- | --- | --- |
| Symbelleuit (D17) | 1-Bit/2-input Digital Comparator 1x & 2x | 5 | 2 |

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
$P_{Q}=3.3V\times1.02238mA\approx3.374mW$

> The power is about 3 mW. Be aware that it takes account of the whole padframe, not just the single standard cell.

## ESD Diode Test
| Reference Pin | I/O Pin | Measured Voltage - Forward | Measured Voltage - Reverse |
| --- | --- | --- | --- |
| VSS | A | $0.7536V$ | $OPEN$ |
| VSS | B | $0.7517V$ | $OPEN$ |
| VSS | L_1x | $0.7503V$ | $1.5896V$ |
| VSS | E_1x | $0.7527V$ | $OPEN$ |
| VSS | G_1x | $0.7546V$ | $1.5847V$ |
| VSS | L_2x | $0.7506V$ | $OPEN$ |
| VSS | E_2x | $0.7514V$ | $1.5822V$ |
| VSS | G_2x | $0.7518V$ | $OPEN$ |
| VDD | A | $0.7461V$ | $OPEN$ |
| VDD | B | $0.7477V$ | $OPEN$ |
| VDD | L_1x | $0.7453V$ | $OPEN$ |
| VDD | E_1x | $0.7460V$ | $OPEN$ |
| VDD | G_1x | $0.7486V$ | $OPEN$ |
| VDD | L_2x | $0.7498V$ | $1.8308V$ |
| VDD | E_2x | $0.7502V$ | $OPEN$ |
| VDD | G_2x | $0.7504V$ | $OPEN$ |

Additional notes:
1. When red port is on VDD and black port is on VSS, it is measured to be $OPEN$.
2. When red port is on VSS and black port is on VDD, it is measured to be $0.7473V$.

> **VSS as reference pin**: Red port is VSS and black port is I/O pin for forward measurement, while it is switched around for reverse measurement

> **VDD as reference pin**: Red port is I/O pin and black port is VDD for forward measurement, while it is switched around for reverse measurement

## Short Test
### VSS as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $743.1\Omega$ |
| B | $743.1\Omega$ |
| L_1x | $744.0\Omega$ |
| E_1x | $744.3\Omega$ |
| G_1x | $744.1\Omega$ |
| L_2x | $746.1\Omega$ |
| E_2x | $745.7\Omega$ |
| G_2x | $745.5\Omega$ |
| VDD | $446.0\Omega$ |

### VDD as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $OPEN$ |
| B | $OPEN$ |
| L_1x | $OPEN$ |
| E_1x | $OPEN$ |
| G_1x | $OPEN$ |
| L_2x | $1827.1\Omega$ |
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
| E_1x | $2258.1\Omega$ |
| G_1x | $1707.4\Omega$ |
| L_2x | $2250.3\Omega$ |
| E_2x | $1706.1\Omega$ |
| G_2x | $1978.2\Omega$ |

### E_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_1x | $OPEN$ |
| L_2x | $2015.8\Omega$ |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### G_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| L_2x | $2252.9\Omega$ |
| E_2x | $2256.6\Omega$ |
| G_2x | $1706.7\Omega$ |

### L_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| E_2x | $OPEN$ |
| G_2x | $OPEN$ |

### E_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_2x | $1977.5\Omega$ |

## Functional Test
### 1-Bit/2-input Digital Comparator 1x

| A | B | L_1x | E_1x | G_1x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | ~$8mV$ | $3.2170V$ | ~$10mV$ | Pass based on the provided truth table above |
| ~$0V$ | ~$3.3V$ | $3.2800V$ | $4mV$ | $4mV$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$0V$ | $8mV$ | $8mV$ | $3.2400V$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$3.3V$ | $3mV$ | $3.2700V$ | $3mV$ | Pass based on the provided truth table above |

> The digital comparator with 1x has passed the functional test.

### 1-Bit/2-input Digital Comparator 1x

| A | B | L_2x | E_2x | G_2x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | $3.2900V$ | $2mV$ | $2mV$ | Failed |
| ~$0V$ | ~$3.3V$ | $3.2960V$ | $3.2960V$ | $2mV$ | Failed |
| ~$3.3V$ | ~$0V$ | $3.2960V$ | $3mV$ | $2.6mV$ | Failed |
| ~$3.3V$ | ~$3.3V$ | $3.2970V$ | $3.2970V$ | $2mV$ | Failed |

> The analysis of the failed test on the digital comparator with 2x has been analyzed on `summary.md`