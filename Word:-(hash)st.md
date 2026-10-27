# #st

<n> #st : Store the top of stack in the nth local. <n> must be inside the range of 1..<locals> given when the frame was created.


### Stack Notation

`n -> `

### Example:

`>: g 1 1 { 1 () 1 #st 2 .r 1 #ld .r } ;`
`>7 g`
`2`
`7`
`>`

This example shows a frame declaration in a word `g`. This frame has one argument and one local. The argument is loaded to the stack with `1 ()`. (Frame arguments are numbered from 1 upward). This argument is put aside in the first local with `1 #st`. Then we put 2 on the stack so the stack is changed. Final we use `1 #ld` to load the local back on the stack and print it.

### See also:

[Code Frames](https://github.com/boredowl-public/K4/wiki/K4-Frames).
[`{` - Start code frame](https://github.com/boredowl-public/K4/wiki/Word---%7B).
[`#ld` - Load a local variable](https://github.com/boredowl-public/K4/wiki/Word:-(hash)ld).
## Named frame symbols

A named local can be assigned with `value |temporary #st`. The symbol supplies its slot index. See [named arguments and locals](K4-Frames#named-arguments-and-locals).
