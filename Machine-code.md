#### Here is the list of OP codes:  

##### basic operations:  
```
00000 [00] "LD_" Take the bbyte at the memory location obtained from the next 2 bbytes and put it in the Register obtained from the last three bits of the switch section.
           [00000] [X] [_ _ _] <- ([_ _ _ _ _ _ _ _ _] & [_ _ _ _ _ _ _ _ _])
           The first bit of the switch is an "indirect" flag. If 1, take the memory location obtained from two bbtyes taken from the memory location and load that into the register.
00001 [01] "STR" Take the Register obtained from the last three bits of the switch section and store it at the memory location obtained from the next 2 bbytes.
           [00000] [X] [_ _ _] -> ([_ _ _ _ _ _ _ _ _] & [_ _ _ _ _ _ _ _ _])
           The first bit of the switch is an "indirect" flag. If 1, take the Register and store it in the memory location obtained from two bbtyes taken from the memory location.
00010 [02] "ADD" split the next bbyte into three Registers. Add Register 2 to Register 1 and store the result into Register 3.
           When the first bit of switch is 1, then take the register obtained from the last 3 bits of the switch, Add the next bbyte to it and store it to the same register.
00011 [03] "SUB" split the next bbyte into three Registers. Subtract Register 2 from Register 1 and store the result into Register 3.
           When the first bit of switch is 1, then take the register obtained from the last 3 bits of the switch, subtract the next bbyte from it and store it to the same register.
00100 [04] "CP_" split the next bbyte into three Registers. Copy Register 1 to Register 3.
00101 [05] "SWP" Swap Register 1 and Register 3.
00110 [06] "LDN" Take the register from the last 3 bits of the switch and Load the next bbyte into it.
00111 [07] "NEG" Take the twos complement negative of Register 1 and store it as Register 3.
```

##### Logical Operations:  
```
01000 [08] "AND" Logical AND Register 1 with Register 2 and store the result into Register 3.
           When the first bit of switch is 1, then take the register obtained from the last 3 bits of the switch, AND the next bbyte with it and store it to the switch register.
01001 [09] "NND" Logical NAND Register 1 with Register 2 and store the result into Register 3.
01010 [10] "OR_" Logical OR Register 1 with Register 2 and store the result into Register 3.
01011 [11] "NOR" Logical NOR Register 1 with Register 2 and store the result into Register 3.
01100 [12] "XOR" Logical XOR Register 1 with Register 2 and store the result into Register 3.
01101 [13] "SHR" Logical shift Register 1 one bit to the right and store the result into Register 3.
01110 [14] "SHL" Logical shift Register 1 one bit to the left and store the result into Register 3.
01111 [15] "NOT" Logical NOT Register 1 and store the result into Register 3.
```

##### Jump Operations:  
The idea is to use a logical jump to jump over the unconditional jump #22
```
10000 [16] "JEQ" jump 4 bbytes ahead if Register 1 equals Register 3.
10001 [17] "NEQ" jump 4 bbytes ahead if Register 1 does not equal Register 3.
10010 [18] "JMT" jump 4 bbytes ahead if Register 1 is more than Register 3.
10011 [19] "NMT" jump 4 bbytes ahead if Register 1 is not more than Register 3. (less than or equal to)
10100 [20] "JLT" jump 4 bbytes ahead if Register 1 is less than Register 3.
10101 [21] "NLT" jump 4 bbytes ahead if Register 1 is not less than Register 3. (more than or equal to)
10110 [22] "JMP" jump to the memory location obtained from the next 2 bbytes.
           The first bit of the switch is an "indirect" flag. If 1, take the memory location obtained from two bbtyes taken from the memory location and jump there instead.
10111 [23] "NOP" jump to the next bbyte (No Operation).
```

##### Experimental Operations: (don't use these (except HLT))  
```
11000 [24] "VID" output the register from the last 3 bits of switch in 9 bit color (3R3G3B) to a pixel array given by the next 2 bbytes. (512 color!) 512x512 resolution!)
11001 [25] "BEP" beep a tone from 0 to 2^18 -1 given the next 2 bbytes. (18 bit sound!)
11010 [26] "MUL" multiply register 1 to Register 2 and put the first bbyte into the switch register and the second bbyte into register 3. 
11011 [27] "SER" Output the switch register to a 9 pin serial connector on the back of the computer.
11100 [28] "SAV" Save the switch register to the stack. (the stack is bottomless)
11101 [29] "LDS" Load top of the stack to the switch register.
11110 [30] "CD_" Open/Close the CD tray/beer holder. (this is a joke)
11111 [31] "HLT" Stop the computer. Output debug info if you have it.
```
