# fdo

Begins a fdo .. floop block that iterates over floating point numbers in steps.

_Must be compiled into a colon definition_.   
_Every fdo must have a corresponding floop_.    

### Stack Notation

`<limit> <start> -> `

The loop operates between the <start> value and the <limit> value. The words I and J will load a floating point value to the stack.    
_Using -I and -J will not work with floating point loops_.  
 
### Example:

The example prints all the numbers steps from 0.0 to 4.0 in 0.25 increments:    

`>0.25 constant step`  
`>: fr 3 .f 10 emit ;`  
`>: x 4.0 0.0 fdo I fr step floop ;`  
`>x`  
`0`  
`0.25`  
`0.5`  
`0.75`  
`1`  
`1.25`  
`1.5`  
`1.75`  
`2`  
`2.25`  
`2.5`  
`2.75`  
`3`  
`3.25`  
`3.5`  
`3.75`  
`>`   

### See Also

[`floop`](https://github.com/boredowl-public/K4/wiki/Word-floop).   
[`I`](https://github.com/boredowl-public/K4/wiki/Word---I).   
