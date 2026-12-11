# Chip Test
This document explains the detailed test and evaluation results of a chip variant.

## Identity
| Team Name | Cell Name | Chip Count | Chip ID
| --- | --- | --- | --- |
| Symbelleuit (D17) | 1-Bit/2-input Digital Comparator 1x & 2x | 5 | 3 |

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
$P_{Q}=3.3V\times1.00437mA\approx3.314mW$

> The power is about 3 mW. Be aware that it takes account of the whole padframe, not just the single standard cell.

## ESD Diode Test
| Reference Pin | I/O Pin | Measured Voltage - Forward | Measured Voltage - Reverse |
| --- | --- | --- | --- |
| VSS | A | $0.7674V$ | $OPEN$ |
| VSS | B | $0.7503V$ | $OPEN$ |
| VSS | L_1x | $0.7521V$ | $1.5972V$ |
| VSS | E_1x | $0.8195V$ | $OPEN$ |
| VSS | G_1x | $0.8263V$ | $1.6183V$ |
| VSS | L_2x | $0.7718V$ | $OPEN$ |
| VSS | E_2x | $0.7962V$ | $OPEN$ |
| VSS | G_2x | $0.8485V$ | $2.1571V$ |
| VDD | A | $0.7570V$ | $OPEN$ |
| VDD | B | $0.7562V$ | $OPEN$ |
| VDD | L_1x | $0.7856V$ | $OPEN$ |
| VDD | E_1x | $0.8495V$ | $1.9215V$ |
| VDD | G_1x | $0.7563V$ | $OPEN$ |
| VDD | L_2x | $0.7525V$ | $1.8893V$ |
| VDD | E_2x | $0.7523V$ | $OPEN$ |
| VDD | G_2x | $0.7735V$ | $OPEN$ |

Additional notes:
1. When red port is on VDD and black port is on VSS, it is measured to be $OPEN$.
2. When red port is on VSS and black port is on VDD, it is measured to be $0.4838V$.

> **VSS as reference pin**: Red port is VSS and black port is I/O pin for forward measurement, while it is switched around for reverse measurement

> **VDD as reference pin**: Red port is I/O pin and black port is VDD for forward measurement, while it is switched around for reverse measurement

## Short Test
### VSS as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $OPEN$ |
| B | $OPEN$ |
| L_1x | $1611.7\Omega$ |
| E_1x | $OPEN$ |
| G_1x | $1635.7\Omega$ |
| L_2x | $OPEN$ |
| E_2x | $OPEN$ |
| G_2x | $1657.6\Omega$ |
| VDD | $OPEN$ |

### VDD as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| A | $749.3\Omega$ |
| B | $883.6\Omega$ |
| L_1x | $772.4\Omega$ |
| E_1x | $870.1\Omega$ |
| G_1x | $899.7\Omega$ |
| L_2x | $767.5\Omega$ |
| E_2x | $769.3\Omega$ |
| G_2x | $826.4\Omega$ |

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
| L_1x | $2217.2\Omega$ |
| E_1x | $OPEN$ |
| G_1x | $OPEN$ |
| L_2x | $OPEN$ |
| E_2x | $2216.8\Omega$ |
| G_2x | $OPEN$ |

### L_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| E_1x | $OPEN$ |
| G_1x | $1724.7\Omega$ |
| L_2x | $OPEN$ |
| E_2x | $OPEN$ |
| G_2x | $1845.2\Omega$ |

### E_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_1x | $2311.6\Omega$ |
| L_2x | $2076.7\Omega$ |
| E_2x | $2165.7\Omega$ |
| G_2x | $OPEN$ |

### G_1x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| L_2x | $OPEN$ |
| E_2x | $OPEN$ |
| G_2x | $1925.9\Omega$ |

### L_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| E_2x | $2141.6\Omega$ |
| G_2x | $OPEN$ |

### E_2x as the reference pin

| Other Pin | Measured Resistance |
| --- | --- |
| G_2x | $2036.5\Omega$ |

## Functional Test
### 1-Bit/2-input Digital Comparator 1x

| A | B | L_1x | E_1x | G_1x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | $3.008mV$ | $3.2938V$ | $3.555mV$ | Pass based on the provided truth table above |
| ~$0V$ | ~$3.3V$ | $3.2957V$ | $2.487mV$ | $2.369mV$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$0V$ | $4.471mV$ | $2.994mV$ | $3.2943V$ | Pass based on the provided truth table above |
| ~$3.3V$ | ~$3.3V$ | $3.239mV$ | $3.2958V$ | $3.605mV$ | Pass based on the provided truth table above |

> The digital comparator with 1x has passed the functional test.

### 1-Bit/2-input Digital Comparator 1x

| A | B | L_2x | E_2x | G_2x | Notes |
| --- | --- | --- | --- | --- | --- |
| ~$0V$ | ~$0V$ | $3.2947V$ | $3.707mV$ | $3.530mV$ | Failed |
| ~$0V$ | ~$3.3V$ | $3.2956V$ | $3.2956V$ | $2.497mV$ | Failed |
| ~$3.3V$ | ~$0V$ | $3.2942V$ | $4.311mV$ | $4.966mV$ | Failed |
| ~$3.3V$ | ~$3.3V$ | $3.2956V$ | $3.2957V$ | $3.452mV$ | Failed |

> The analysis of the failed test on the digital comparator with 2x has been analyzed on `summary.md`