# zero

Convert a zero or non zero value on the stack to a true or false value (0xffff..ffff or 0x0000..0000)

### Stack Notation

`n1 -> b1` - b1=0 if n1=0 else b1=0xffff..ffff

### Example:

`7 zero .?`   
`true>`    
`>7 zero .x`   
`0xffffffffffffffff>`   
`>`   

In the first line, zero reports 7 as true. In the second we can see that `7 zero` produces the value 0xffff..ffff on the stack.

### See also:

[K4 Booleans](https://github.com/boredowl-public/K4/wiki/K4-Booleans)
