This is the page for the vlenb CSR.

# Organisation

This CSR defines the vector register witdth VLEN in bytes (`vlenb = VLEN / 8`). vlenb is a constant and this CSR exists because otherwise it would take multiple registers to calculate VLEN in bytes. 

| Bits | Name | Description |
| --- | --- | --- |
| XLEN-1 : 0 | vlenb | Width of a vector register [bytes] |