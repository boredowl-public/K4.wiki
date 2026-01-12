# .x

Prints the top of the stack as a hexadecimal number.

Unlike `.` it does ot evaluate the tos to see if it is a String. The value is always treated as an integer number.

### Stack Notation

`<hex> -> `

### Example:

`>0x1234`   
`>.x`   
`0x1234>`   
`>(* Even if we put the address of the stringbuffer on the stack, it prints that address as hexadeximal *)`   
`>$> .x`   
`0x000000010473e6dd>`   
`>`   

### See also:

[`.`]()
[`..x`]()
[`.d`]()
