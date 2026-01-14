# type

Takes an arbitrary machine memory address from the top of stack and attempts to print a null terminated string to the console. It has no logic to determine if an address is readable or represents a string.

_This word is indiscriminate. It will read from any address and consequently may run afoul of you machine's bus-violation or memory protection systems. K4 will crash if you read from an illegal address_

### Stack Notation

` <addr> -> `

### Example:

`>blk& type`   
`>$> type`   
`>." Hello!"`   
`>type`   
`Hello!>`   

In the first instance, the block buffer address is pushed and type is executed. The block buffer is empty (filled with 0) so nothing prints out.   

In the second instance, the StringBuffer address is pushed. The StringBuffer is empty so nothing is printed. Then we copy 'Hello!' into the StringBuffer and repeat so that 'Hello!' prints.

### See also:

[`.`](https://github.com/boredowl-public/K4/wiki/Word---(dot))   
[`blk&`](https://github.com/boredowl-public/K4/wiki/Word---blk&)   
[`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater))    
