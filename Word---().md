# ()

<n> () : push the nth argument onto stack. <n> must be inside the range of <args> given when the frame was created.


### Stack Notation

`%stack%`

### Example:

`>: f4 4 .f ;`   
`>: g 1 0 { 1 () f4 } ;`   
`>1.23 g`   
`1.23>`   

This example shows a frame declaration in a word `g`. This frame has one argument and it is loaded to the frame with `1 ()`. (Frame arguments are numbered from 1 upward). The word then prints the argument as a floating point number (using the co-declared f4 word). 


...

### See also: