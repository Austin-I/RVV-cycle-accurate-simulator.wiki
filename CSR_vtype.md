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

By only looking at a single vector register (ignoring grouping), the maximum number of elements that can be operated on with a single vector instruction is: `VLMAX = VLEN / SEW`.


<img width="880" height="227" alt="vtype_sew" src="https://github.com/user-attachments/assets/2728a1fe-3105-4462-ae72-dc51701c30ae" />


## vlmul

This is the vector register grouping value and determines the vector Length Multiplier (LMUL).
The LMUL value is given by $LMUL = 2^k$, where $k = vlmul[2:0] \in \{-3, -2, -1, 0, 1, 2, 3\}$.

|vlmul[2:0] | LMUL | #groups | VLMAX | Registers grouped with register n |
| --------- | ---- | ------- | ----- | --------------------------------- |
| 0b100 | - | - | - | reserved |
| 0b101 | 1/8 | 32 | VLEN/SEW/8 | v n (single register in group) | 
| 0b110 | 1/4 | 32 | VLEN/SEW/4 | v n (single register in group) |
| 0b111 | 1/2 | 32 | VLEN/SEW/2 | v n (single register in group) |
| 0b000 | 1 | 32 | VLEN/SEW  |v n (single register in group) |
| 0b001 | 2 | 16 | 2*VLEN/SEW | v n, v n+1 |
| 0b010 | 4 | 8 | 4*VLEN/SEW | v n, ..., v n+3 |
| 0b011 | 8 | 4 | 8*VLEN/SEW | v n, ..., v n+7 |

The grouped VLMAX is calculated with `VLMAX = LMUL * (VLEN / SEW)`.

## vma and vta

These values are for setting how destination elements are set for tail elements and inactive elements in the bit-mask, since these elements are not receiving new results from the vector operation.

| vta | vma | Tail Elements | Inactive Elements |
| --- | --- | --- | --- |
| 0 | 0 | undisturbed | undisturbed |
| 0 | 1 | undisturbed | agnostic |
| 1 | 0 | agnostic | undisturbed |
| 1 | 1 | agnostic | agnostic |

With the undisturbed behaviour, the unset destination elements must remain the same and therefore must be read first to preserve the value.
With the agnostic behaviour, it does not matter what the unset destination elements are set to, there is no need to read first, this is simpler, faster and more efficient. 

## vill

Encodes whether the previous set vtype instruction provided an illegal value. If vill is set, then all other values of vtype are set to 0 and an instructions that require vtype will raise an illegal-instruction exception.

