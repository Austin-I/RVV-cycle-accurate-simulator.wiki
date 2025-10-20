This is the page for the vxsat CSR.

# Organisation

The vxsat CSR holds a 1-bit value that indicates whether a fixed-point instruction had to saturate (clamp) an output value.

| Bits | Name | Description |
| --- | --- | --- |
| XLEN-1:1 | - | Zeros. |
| 0 | vxsat | If a fixed-point instruction saturated an output value. |