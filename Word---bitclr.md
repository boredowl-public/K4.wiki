# bit+

`<x> <n> bit-` - Clears the nth bit in the value x. The least significant bit of x is 0.

### Stack Notation

`x b -> x & ~(1<<n)`

### Example:

`>0 1 bit+ .x`   
`0x0000000000000002>0 0 bit+ .x`   
`0x0000000000000001>0 7 bit+ ..x`   
`0x0000000000000080>7 bit- ..x`   
`0x0000000000000000>7 bit~ ..x`   
`0x0000000000000080>6 bit+ ..x`   
`0x00000000000000c0>7 bit- ..x`   
`0x0000000000000040>`   
 

### See also:

[`bit-`](https://github.com/boredowl-public/K4/wiki/Word---bitset)    
[`bit~`](https://github.com/boredowl-public/K4/wiki/Word---bittgl)
