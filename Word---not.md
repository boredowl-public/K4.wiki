# not

Negates the boolean value of the top of the stack.

_In K4 true has the numeric value -1 (0xfff.fff) and false the value 0_

A non zero value is regarded as true so that negation will push 0 (false). A zero value will push true (-1). This operation is used in conjunction with other logical operators (and, or, xor etc) to negate the result of an expression.

### Stack Notation

` <n> -> </n> `

### Example:

`>1 not .r`  
`0`  
`>2 not .r`  
`0`  
`>0 not .r`  
`-1`  
`>-1 not .r`  
`0`  
`>true not .?`  
`false>`  
`>false not .?`  
`true>`  
`>`   

### See also:

[false](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-false).   
[true](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-true).   
