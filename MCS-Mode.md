**NOTE** For the MCS mode, you have to use the specific branch [yf_laptop](https://github.com/yfujii02/TDCKC705/tree/yf_laptop) for this moment (21/Jan/2021).


Data format
===

| header 8bytes | Magic word 32-bit(xAAAAAAAA) + x000 + BufferLabel[3:0] + Spill count[15:0] |
|-----|-----|
| CountCh0[15:0],CountCh1[15:0],...,CountCh72[15:0],CountCh73[15:0]| <-- for Relative time 0 |
| CountCh0[15:0],CountCh1[15:0],...,CountCh72[15:0],CountCh73[15:0]| <-- for Relative time 1 |
| ... | ... |
| CountCh0[15:0],CountCh1[15:0],...,CountCh72[15:0],CountCh73[15:0]| <-- for Relative time 1088 |
| footer 8bytes | Magic word 16-bit(xFFFF) + EventMatch[15:0] + #RecordedMRSync[31:0] |

Register values
===

| Address (hex) | Description | n-bytes/n-bit |
|---|---|---|
| 00 | Run mode [*](#run-mode) | 3-bit |
| 01 | Run start   | 1-bit |
| 02 | Soft reset   | 1-bit |
| 03 | Board ID (RO) | 4-bit |
| 04~ | Spill number (RO) | 4-byte |
| 08~ | Header (not in use) | 4-byte |
| 0C~ | Footer (not in use) | 4-byte |
| 10~ | Channel mask for MPPC | 8-byte |
| 18~ | Channel mask for PMT | 15-bit |
| 1A | Enable FMC debug output | 1-bit |
| 1B | Delay for the test signal | 1-byte |
| 1D | Spill division [**](#spill-divide) | 4-bit |

___
### Run mode
| Mode | Description |
|---|---|
|3'h0 | Normal |
|3'h1 | N/A |
|3'h2 | N/A |
|3'h3 | N/A |
|3'h4 | N/A |
|3'h5 | N/A |
|3'h6 | N/A |
|3'h7 | N/A |
___
### Spill divide
| Value | #of MR sync to separate the histogram |
|---|---|
| 4'h0 | Every XXX |