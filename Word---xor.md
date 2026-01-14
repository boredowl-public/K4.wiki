# xor

Bitwise exclusive or of the tos and tos-1 values.

Exclusive or is the boolean operation that results in true only when the operands differ. K4 does this on every bit of the two integers provides and pushes the result.

The values of the boolean constants `true` and `false` are such that `xor` on the boolean constants has the expected result.

### Stack Notation

`<n1> <n2> -> <n1 xor n2>`

### Example:

`>0 1 xor .`   
`1>`   
`>1 1 xor .`   
`0>true false xor .?`   
`true>`   
`>true true xor .?`   
`false>`   
`>false false xor .?`   
`false>`   
`>`   

### See also:

[and](https://github.com/boredowl-public/K4/wiki/Word---and).   
[or](https://github.com/boredowl-public/K4/wiki/Word---or).   