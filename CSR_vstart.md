This is the page for the vstart CSR.

# Organisation

The vstart CSR contains the index for the starting element of vector execution, the results of the elements before vstart are undisturbed. This CSR is used for exception and trap recovery, the element that raised the exception/trap is stored (assumes lower indexed elements computed successfully) and executes from that index in the first vector computation after recovery. Once a valid instruction is executed, vstart is reset to 0.

| Bits | Name | Description |
| --- | --- | --- |
| XLEN-1 : 0 | vstart | Start element of vector instruction execution |



The instruction after an exception/trap recovery executes from index `vstart` to index `vl - 1`.