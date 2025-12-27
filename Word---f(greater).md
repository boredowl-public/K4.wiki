# f>

Floating point greater than operation. Compare two floating point values on top of stack and push a boolean if one is greater than the other.

### Stack Notation

`n1 n2 -> b1`

b1 is boolean, true if n2 (tos-1) is greater than n1 (tos).

### Example:

`>1.2`    
`>3.4`    
`>f> .?`    
`false>`    
`>3.4`    
`>1.2`    
`>f> .?`    
`true>`    
`>`    

The example shows that 1.2 is not greater than 3.4, but 3.4 is greater than 1.2

### See also

[Floating Point Numbers](https://github.com/boredowl-public/K4/wiki/Floating-point-numbers)   
[`f<`](https://github.com/boredowl-public/K4/wiki/Word---f(less))     
[`feq`](https://github.com/boredowl-public/K4/wiki/Word---feq)    
