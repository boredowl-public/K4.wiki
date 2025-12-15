# and

`<n1> <n2> and` - perform a bitwise logical and popping n1 and n2 and push the result. Because true and false are represented as all binary ones or all zeros, the bitwise operations on true and false are logical operations. However two values that are non-zero and can be treated as true values where booleans are used may not and together to produce a non-zero (true) result. To convert numeric values to logical ones that can be treated as booleans use the `zero` word.

### Stack Notation

`n1 n2 -> n1.n2`

### Example:

`>true true and .?`   
`true>`   
`>true false and .?`   
`false>`   
`>false true and .?`   
`false>`   
`>false false and .?`   
`false>`   
`>0x 3 and .x`   
`0x0000000000000001>`   
`>`   

The first four operations show the results of anding true and false in all four combinations.   

The last operation shows the numerical output of bitwise anding.   

### See also:

[`zero`](https://github.com/boredowl-public/K4/wiki/Word---zero)
