This is the page for the vxsat CSR.

# Organisation

The vxsat CSR holds a 1-bit value that indicates whether a fixed-point instruction had to saturate (clamp) an output value. This is an independent register, but its value is reflected in the [vcsr CSR](https://github.com/Austin-I/RVV-cycle-accurate-simulator/wiki/CSR_vxsat/CSR_vcsr).

| Bits | Name | Description |
| --- | --- | --- |
| XLEN-1:1 | - | Zeros. |
| 0 | vxsat | If a fixed-point instruction saturated an output value. |