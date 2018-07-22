#### Word Size
instructions are 9 bits long: 
9 bit words are called baker's bytes (or bbytes for short) 
#### The Machine Code 
Commands typically come in packs of two or three bbytes. For arithmetic operators, there is a 5 bit operator, a 4 bit switch, and then one or two bbytes of operand.
```
  OP code      Switch      Extra bbyte
[_ _ _ _ _] + [_ _ _ _] + [_ _ _ _ _ _ _ _ _]
```
When the switch has a 1 as the first bit, ignore the rest of the switch, split the extra bbyte into 3 registers and do [Reg 1] (operand) [Reg 2] -> [Reg 3]
When the switch is a 0, take the remaining 3 bits as a register and the extra bbyte as a number and do [Reg 1] (operand) [Number] -> [Reg 1]

#### Registers
There are 8 registers, each register is a 9 bit word:  
```
000 Register A | 100 Register E
001 Register B | 101 Register F
010 Register C | 110 Register G
011 Register D | 111 Register H
```

#### Addresses
Addresses are 18 bits long.
Each memory word is 9 bits.  
The #0 load, #1 store, and #22 jump are three bbytes long.  
We get those 18 bits by concatenating the next two bbytes into an address.  
