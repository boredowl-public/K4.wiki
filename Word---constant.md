# constant

Creates a word that forms a named constant. When the named constant word is executed the corresponding value is placed on the stack.

When constants are created from string literals, the constant is flagged as a string literal.

### Stack Notation

`<v> ->`

### Example:

`>3 constant three`  
`>." Hello, World" constant hello`  
`>3.141529 constant pi`  
`>three .`  
`3>`  
`>hello .`  
`Hello, World>`  
`>pi 17 .f`  
`3.141529>`  
`>`   

### See also:

[variable](https://github.com/boredowl-public/K4/wiki/Word---variable)   
