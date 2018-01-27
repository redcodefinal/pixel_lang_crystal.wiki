### Control Code
0x2

### Color Structure

Pause Instruction

0bCCCCTTTTTTTTTTTTTTTTTTTT
C = Control Code (Instruction) [4 bits]
T = Time (Cycles to wait) [20 bits]

### Description
Tells a piston to wait for Time + 1 cycles.