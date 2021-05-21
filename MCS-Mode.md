**NOTE** For the MCS mode, you have to use the specific branch [yf_laptop](https://github.com/yfujii02/TDCKC705/tree/yf_laptop) for this moment (21/Jan/2021).


Data format
===

| Data type | Description |
|-----|-----|
| header 8bytes | Magic word 32-bit(xAAAAAAAA) + x000 + BufferLabel[3:0] + Spill count[15:0] |
| CountCh0[15:0],CountCh1[15:0],...,CountCh72[15:0],CountCh73[15:0]| Number of hits / channel at relative time = 0 |
| CountCh0[15:0],CountCh1[15:0],...,CountCh72[15:0],CountCh73[15:0]| Number of hits / channel at relative time = 1 |
| ... | ... |
| CountCh0[15:0],CountCh1[15:0],...,CountCh72[15:0],CountCh73[15:0]| Number of hits / channel at relative time = T_Max |
| footer 8bytes | Magic word 16-bit(xFFFF) + EventMatch[15:0] + #RecordedMRSync[31:0] |

**T_Max=1088**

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
| 40-41 | # of 1CLK coincidence (40=[15:8]) | 2-byte |
| 42-43 | # of 2CLK coincidence | 2-byte |
| 44-45 | # of 3CLK coincidence | 2-byte |
| 46-47 | # of 4CLK coincidence | 2-byte |
| 4D | Enable edge detection for TC (def. 2'b11=2'd3) | 1-byte |
| 4E | Enable edge detection for BH (def. 2'b11=2'd3) | 1-byte |
| 4F | Enable edge detection for Old hodoscope AllOR (def. 1'b1) | 1-byte |

___
### Run mode
| Mode | Description |
|---|---|
|3'h0 | Normal operation  |
|3'h1 | N/A |
|3'h2 | N/A |
|3'h3 | N/A |
|3'h4 | Test pulse enabled |
|3'h5 | Test pulse enabled |
|3'h6 | Test pulse enabled |
|3'h7 | Test pulse enabled |
___
### Spill divide
| Value | #of MR sync to separate the histogram |
|---|---|
| 4'h0 | NMRSYNC[11]==1 && NMRSYNC[10:0]==0, ~10.5ms for 5.2us cycle |
| 4'h1 | NMRSYNC[12]==1 && NMYSYNC[11:0]==0, ~21ms |
| 4'h2 | NMRSYNC[13]==1 && NMYSYNC[12:0]==0, ~43ms |
| 4'h3 | NMRSYNC[14]==1 && NMYSYNC[13:0]==0, ~85ms |
| ...  | ... |
| 4'h9 | NMRSYNC[20]==1 && NMYSYNC[19:0]==0, ~5.4sec |
| Others | Not divide |