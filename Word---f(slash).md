# f/

Floating point division operation. Divide tos-1 by tos as two floating point values and push result.

### Stack Notation

`n1 n2 -> n1/n2`

### Example:

`>: F 17 .f ;`   
`>1.2 3.4 f+ F`   
`4.5999999999999996>`   
`>1.2 3.4 f- F`   
`-2.2000000000000002>`   
`>1.2 3.4 f/ F`   
`0.35294117647058826>`   
`>1.2 3.4 f* F`   
`4.0800000000000001>`   
`>`   

The example defines a floating point print word 'F' that prints all available digits of a floating point number.   
The subsequent lines show the results of the four basic arithmetic operators.    
     
_Note that rounding errors here are as expected for binary floating point numbers_

### See also

[Floating Point Numbers](https://github.com/boredowl-public/K4/wiki/Floating-point-numbers)   
[`f.` - Printing floats](https://github.com/boredowl-public/K4/wiki/Word---(dot)f) 