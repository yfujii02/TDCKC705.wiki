**NOTE** For the TDC mode, you have to use the specific branch [master](https://github.com/yfujii02/TDCKC705) or [yuna](https://github.com/yfujii02/TDCKC705/tree/yuna) for this moment (23/Mar/2021).


Data format
===
| Data type | Contents |
|-----|-----|
| header 13bytes | Magic word 32-bit(0x01234567) + Spill count[15:0] + 0x0 + Board ID[3:0] + Reserved(0x0123456789ABC)|
| ... | ... |
| Hit(i)   | Main hodoscope (MPPC)[63:0], New PMT[1:0], Old PMT[5:0], TC[1:0], BH[1:0], MR Sync, TDC[26:0]|
| Hit(i+1) | Main hodoscope (MPPC)[63:0], New PMT[1:0], Old PMT[5:0], TC[1:0], BH[1:0], MR Sync, TDC[26:0]|
| ... | ... |
| footer 13bytes | Magic word 32-bit(0xAAAAAAAA) + Spill count[15:0] + Event-matching count[15:0] + Write count[31:0] + Reserved(0xAB) |

Register values
===

| Address (hex) | Description | n-bytes/n-bit |
|---|---|---|
| 00 | Run mode [*](#run-mode) | 3-bit |
| 01 | Run start | 1-bit |
| 02 | Soft reset | 1-bit |
| 03 | Board ID (RO) | 4-bit |
| 04~07 | Spill number (RO) | 4-byte |
| 08~0B | Header (def. 0x01234567) | 4-byte |
| 0C~0F | Footer (def. 0xAAAAAAAA) | 4-byte |
| 10~17 | Channel mask for MPPC | 8-byte |
| 18~19 | Channel mask for PMT | 2-byte |
| 1A-1C | Reserved | 3-byte |
| 1D | Spill count reset | 1-bit |
| 1E | (debug) SMA Input (PSPILL) | 1-byte |
| 1F | (debug) SMA Input (Event Match) | 1-byte |
| 20~23 | (Positive) Time width of pseudo PSPILL (def. 0.5ms) | 4-byte |
| 24~27 | (Negative) Time width of pseudo PSPILL (def. 0.5ms) | 4-byte |
| 28~2B | Frequency of pseudo MR sync (def. 1MHz, 1us) | 4-byte |
| 2C | Enable pseudo PSPILL | 1-bit |
| 2D | Enable pseudo MR sync | 1-bit |
| 2E | SMA Input [1:0] = [Event Match, PSPILL] | 2-bit |
| 2F | Polarity flip, [1:0] = [Event Match, PSPILL] = (def.)[1,1] (0: flip, 1: no flip) | 2-bit |
| 30 | Delay for PSPILL (val*5ns) | 1-byte |
| 31 | Delay for MR Sync (val*5ns) | 1-byte |
| 32 | Delay for Event Match (val*5ns) | 1-byte |
| 33-34 | Delay for BH 1byte/ch (val*5ns) | 2-byte |
| 35-36 | Delay for TC 1byte/ch (val*5ns) | 2-byte |
| 37 | Delay for MPPC (val*5ns) | 1-byte |
| 38 | Delay for Old PMT (val*5ns) | 1-byte |
| 39 | Delay for Old PMT ALLOR (val*5ns) | 1-byte |
| 3A | Delay for New PMT (val*5ns) | 1-byte |

___
### Run mode
| Mode | Description |
|---|---|
|3'h0 | TDC? |
|3'h1 | MCS? |
|3'h2 | N/A |
|3'h3 | N/A |
|3'h4 | N/A |
|3'h5 | N/A |
|3'h6 | N/A |
|3'h7 | Test? |
___
