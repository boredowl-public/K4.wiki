# feq

Floating point greater than operation. Compare two floating point values on top of stack and push a boolean if equal to.

### Stack Notation

`n1 n2 -> b1`

b1 is boolean, true if n2 equal to n1 when values are treated as floating point.

### Example:

`>1.2`    
`>3.4`    
`>feq .?`    
`false>`    
`>3.4`    
`>3.4`    
`>feq .?`    
`true>`    
`>`    

The example shows that 1.2 is not equal to 3.4, but 3.4 is equal to 3.4

### See also

[Floating Point Numbers](https://github.com/boredowl-public/K4/wiki/Floating-point-numbers)   
[`f<`](https://github.com/boredowl-public/K4/wiki/Word---f(less))     
[`f>`](https://github.com/boredowl-public/K4/wiki/Word---f(greater)) 