# ..x

Prints the top of the stack as a hexadecimal number.

Unlike `.` it does ot evaluate the tos to see if it is a String. The value is always treated as an integer number.

### Stack Notation

`<hex> -> <hex>`

_(No nett effect on stack)_

### Example:

`>0x1234`   
`>..x`   
`0x1234>`   
`>(* Even if we put the address of the stringbuffer on the stack, it prints that address as hexadeximal *)`   
`>$> ..x`   
`0x000000010473e6dd>`   
`>`   

### See also:

[`.`](https://github.com/boredowl-public/K4/wiki/Word---(dot)) For plain printing.  
[`..x`](https://github.com/boredowl-public/K4/wiki/Word---(dot)x). For same effect popping stack.   
[`.d`](https://github.com/boredowl-public/K4/wiki/Word---(dot)d) For decimal equivalent.    
