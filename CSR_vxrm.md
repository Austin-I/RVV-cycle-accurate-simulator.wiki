This is the page for the vxrm CSR.

# Organisation

The vxrm CSR holds the value for the fixed-point rounding mode. This is an independent register, but its value is reflected in the [vcsr CSR](CSR_vcsr). 

| Bits | Name | Description |
| --- | --- | --- |
| XLEN-1:2 | - | Zeros. |
| 1:0 | vxrm | The FP rounding mode. |

## vxrm

The rounding mode dictates how a fixed-point value is converted into an integer. Given that v is the pre-rounded result, d is the number of decimal bits and r is the rounding increment (1 bit integer), where `v[d] = (v >> d)`, then rounded results is as follows; `round(v, d) = v[d] + r`. 


|vxrm[1:0] | Abbreviation | Rounding Mode | Rounding increment, r |
| --- | --- | --- | --- |
| 0b00 | rnu | round-to-nearest-up (add +0.5 LSB) | v[d-1] |
| 0b01 | rne | round-to-nearest-even | v[d-1] & (v[d-2:0]≠0 \| v[d])|
| 0b10 | rdn | round-down (truncate) | 0 |
| 0x11 | rod | round-to-odd (OR bits into LSB, aka "jam") | !v[d] & v[d-1:0]≠0 |

For signed fixed-point rounding, it is as follows: `round(v, d) = (signed(v) >> d) + r`.

### rne

Rounds up (r = 0b1) when `decimal = >0.5`, or when `decimal = 0.5` AND result would be odd without rounding.

### rod

Rounds up (r = 0b1) if the result is even (when truncated) and decimal is non-zero. The rounded result is only even when the pre-rounded results is exactly an even number (`decimal = 0.0`).

