#### instructions are 9 bits long: 
9 bit words are called baker's bytes (or bbytes for short)  
Typically, commands come in packs of two bbytes (some come in threes). A 5 bit OP code, a 4 bit switch, and then 9 more bits for additional space.
```
  OP code      Switch      Extra bbyte
[_ _ _ _ _] + [_ _ _ _] + [_ _ _ _ _ _ _ _ _]
```
When the switch has a 1 as the first bit, ignore the rest of the switch, split the extra bbyte into 3 registers and do [Reg 1] (operand) [Reg 2] -> [Reg 3]
When the switch is a 0, take the remaining 3 bits as a register and the extra bbyte as a number and do [Reg 1] (operand) [Number] -> [Reg 1]

There are 8 registers, each register is a 9 bit word:  
```
000 Register A | 100 Register E
001 Register B | 101 Register F
010 Register C | 110 Register G
011 Register D | 111 Register H
```

#### Addresses are 18 bits long.
Each memory word is 9 bits.  
The #0 load, #1 store, and #22 jump are three bbytes long.  
We get those 18 bits by concatenating the next two bbytes into an address.  

#### Here is the list of OP codes:  

##### basic operations:  
```
00000 [00] "LD_" Take the bbyte at the memory location obtained from the next 2 bbytes and put it in the Register obtained from the last three bits of the switch section.
           [00000] [X] [_ _ _] <- ([_ _ _ _ _ _ _ _ _] & [_ _ _ _ _ _ _ _ _])
           The first bit of the switch is an "indirect" flag. If 1, take the memory location obtained from two bbtyes taken from the memory location and load that into the register.
00001 [01] "STR" Take the Register obtained from the last three bits of the switch section and store it at the memory location obtained from the next 2 bbytes the Register obtained from the last three bits of the switch section.
           [00000] [X] [_ _ _] -> ([_ _ _ _ _ _ _ _ _] & [_ _ _ _ _ _ _ _ _])
           The first bit of the switch is an "indirect" flag. If 1, take the Register and store it in the memory location obtained from two bbtyes taken from the memory location.
00010 [02] "ADD" split the next bbyte into three Registers. Add Register 2 to Register 1 and store the result into Register 3.
00011 [03] "SUB" split the next bbyte into three Registers. Subtract Register 2 from Register 1 and store the result into Register 3.
00100 [04] "CP_" Copy the From Register to the To Register. The To Register gets overwritten.
00101 [05] "SWP" Swap the From Register and the To Register.
00110 [06] "LDN" Load the next 9 bits into the To Register.
00111 [07] "NEG" Take the twos complement negative of the From Register and store the result into the To Register.
```

##### Logical Operations:  
```
01000 [08] "AND" Logical AND the From Register and the To Register and store the result into the To Register.
01001 [09] "NND" Logical NAND the From Register and the To Register and store the result into the To Register.
01010 [10] "OR_" Logical OR the From Register and the To Register and store the result into the To Register.
01011 [11] "NOR" Logical NOR the From Register and the To Register and store the result into the To Register.
01100 [12] "XOR" Logical XOR the From Register and the To Register and store the result into the To Register.
01101 [13] "SHR" Logical shift the From Register one bit to the right and store the result into the To Register.
01110 [14] "SHL" Logical shift the From Register one bit to the left and store the result into the To Register.
01111 [15] "NOT" Logical NOT the From Register and store the result into the To Register.
```

##### Jump Operations:  
```
10000 [16] "JEQ" jump 2 bbytes ahead if the From Register equals the To Register.
10001 [17] "NEQ" jump 2 bbytes ahead if the From Register does not equal the To Register.
10010 [18] "JMT" jump 2 bbytes ahead if the From Register is more than the To Register.
10011 [19] "NMT" jump 2 bbytes ahead if the From Register is not more than the To Register. (less than or equal to)
10100 [20] "JLT" jump 2 bbytes ahead if the From Register is less than the To Register.
10101 [21] "NLT" jump 2 bbytes ahead if the From Register is not less than the To Register. (more than or equal to)
10110 [22] "JMP" jump to the memory location obtained from the last 2 bits of the instruction and the next bbyte.
10111 [23] "NOP" jump to the next bbyte (No Operation)
```

##### Experimental Operations: (don't use these (except HLT))  
```
11000 [24] "VID" output the From register in 9 bit color (3R3G3B) to a pixel array given by the last 2 bits of the instruction and the next bbyte. (512 color!)
11001 [25] "BEP" beep a tone from 0 to 2^18 -1 given from concatenating the From Register to the To Register. (18 bit sound!)
11010 [26] "MUL" multiply the From Register to the To Register and put the first bbyte into the From Register and the second bbyte into the To register. 
11011 [27] "SER" Output the From register to a 9 pin serial connector on the back of the computer.
11100 [28] "SAV" Save the From Register to the stack. (the stack is bottomless)
11101 [29] "LDS" Load top of the stack to the To Register.
11110 [30] "CD_" Open/Close the CD tray/beer holder. (this is a joke)
11111 [31] "HLT" Stop the computer. Output debug info if you have it.
```
