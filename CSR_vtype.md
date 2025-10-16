This is the page for the vtype CSR.

# Organisation

The vtype CSR determines the organisation of elements in each vector register and how multiple vector registers are grouped.
It has the following organisation:

| Bits | Name | Description |
| --- | --- | --- |
| XLEN-1 | vill | Illegal value if set |
| XLEN-2:8 | 0 | Reserved if non-zero |
| 7 | vma |Vector mask agnostic |
| 6 | vta | Vector tail agnostic |
| 5:3 | vsew[2:0] | Selected Element Width (SEW) setting |
| 2:0 | vlmul[2:0] | Vector register group multiplier (LMUL) setting |



Here is how the vtype CSR is broken down for RV32 (XLEN = 32):

<img width="805" height="66" alt="csr_vtype_rv32" src="https://github.com/user-attachments/assets/3f4fbffe-8fbb-439f-8c32-2933204d69bc" />



## vsew

This is the dynamic Selected Element Width (SEW) value and it is the size of an element in a vector register (and therefore determines the number of elements in a vector register).

| vsew[2:0] | SEW |
| --- | --- |
| 0x0 | 8 |
| 0x1 | 16 |
| 0x2 | 32 |
| 0x3 | 64 |
| ≥ 0x4 | Reserved |

By only looking at a single vector register (ignoring grouping), VLMAX = VLEN / SEW.


<img width="880" height="227" alt="vtype_sew" src="https://github.com/user-attachments/assets/2728a1fe-3105-4462-ae72-dc51701c30ae" />


## vlmul

