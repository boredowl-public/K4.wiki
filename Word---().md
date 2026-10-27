# ()

<n> () : push the nth argument onto stack. <n> must be inside the range of <args> given when the frame was created.


### Stack Notation

`n -> argument-n`

### Example:

`>: f4 4 .f ;`   
`>: g 1 0 { 1 () f4 } ;`   
`>1.23 g`   
`1.23>`   

This example shows a frame declaration in a word `g`. This frame has one argument and it is loaded to the frame with `1 ()`. (Frame arguments are numbered from 1 upward). The word then prints the argument as a floating point number (using the co-declared f4 word). 

`>: h 2 0 { 1 () f4 space 2 () f4 } ;`   
`>1.1 2.2 h`   
`2.2 1.1>`   

The second example shows how two arguments are handled. Note that the first argument (`1 ()`) is the rightmost argument (topmost on the calling stack).

### See also:

[Code Frames](https://github.com/boredowl-public/K4/wiki/K4-Frames).    
[`{` - Start code frame](https://github.com/boredowl-public/K4/wiki/Word---%7B).    

## Named frame symbols

A named argument such as `|inputval` performs this fetch automatically; do not follow it with another `()`. See [named arguments and locals](K4-Frames#named-arguments-and-locals).
