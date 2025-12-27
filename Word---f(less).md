# f<

Floating point greater than operation. Compare two floating point values on top of stack and push a boolean if one is less than the other.

### Stack Notation

`n1 n2 -> b1`

b1 is boolean, true if n2 (tos-1) is less than n1 (tos).

### Example:

`>1.2`    
`>3.4`    
`>f< .?`    
`true>`    
`>3.4`    
`>1.2`    
`>f< .?`    
`false>`    
`>`    

The example shows that 1.2 is less than 3.4, but 3.4 is not less than 1.2

### See also

[Floating Point Numbers](https://github.com/boredowl-public/K4/wiki/Floating-point-numbers)   
[`f>`](https://github.com/boredowl-public/K4/wiki/Word---f(greater))     
[`feq`](https://github.com/boredowl-public/K4/wiki/Word---feq)    