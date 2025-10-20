This is the page for the vl CSR.

# Organisation

The vector length (_vl_) CSR is an unsigned integer that sets the number of elements that will be computed. If _vl_ is set to N, then the following vector instructions calculates the results for the first N elements in the vector, the remaining elements are known as the tail. The tail elements are handled according to the vta value in the [vtype CSR](CSR_vtype).

| Bits | Name | Description |
| --- | --- | --- |
| XLEN-1 : 0 | vl | Vector length |

## vl

The vl is an unsigned integer so it can be set to up to $2^{XLEN} - 1$. However, the hardware cannot support such a large vector length. If the programmer sets vl to larger than the maximum number of elements in a single vector (VLMAX, see [vtype CSR](CSR_ctype)), then the hardware clamps vl down to VLMAX.

The Application Vector Length (AVL) is the size of the vector that the user wants to compute. Therefore, vl is clamped to `vl = min(AVL, VLMAX)`.


## Loop


What you will see when `AVL > VLMAX`, the program will loop through AVL in intervals of VLMAX until the application vector is fully computed. In each loop, the vl is set (VLMAX calculated and compared with AVL to get vl), vector operation(s) performed and AVL reduced (`AVL -= vl`), until `AVL = 0`.

