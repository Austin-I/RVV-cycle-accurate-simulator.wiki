Welcome to the RVV-cycle-accurate-simulator wiki!


Here are some notes from building this program and going through the RISC-V ISA standard (RVV specifically).
 
# Vector registers and CSRs

There are 32 vector registers (from _v0_ to _v31_), each of length **VLEN** [bits].

There are also seven CSRs (Control-Status Registers) of width **XLEN** [bits] (32 bits for RV32 and 64 bits for RV64):
| No. | CSR | OK | Description |
| --- | --- | --- | --- |
|1 | [vstart](CSR_vstart) | ✅ | Vector start element index.                      |
|2 | [vxsat](CSR_vxsatv) | ✅ | Fixed-point saturate flag.                       |
|3 | [vxrm](CSR_vxrm)  | ✅ | Fixed-point rounding mode.                         |
|4 | [vcsr](CSR_vcsr)  | ✅ | Vector control and status registers. (extra ones?) |
|5 | [vl](CSR_vl)    | ✅ | Vector length.                                       |
|6 | [vtype](CSR_vtype) | ✅ | Vector data type register.                        |
|7 | [vlenb](CSR_vlenb)  | ✅ | VLEN / 8 (vector register length in bytes).       |

_CSRs 1-4 are Unprivileged Read-Write (URW) and 5-7 are Unprivileged Read-Only (URO)._


