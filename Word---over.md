# over

Take tos-1 (second item on stack) and duplicate it back to stack.

### Stack Notation

`<n2> <n1> -> <n2> <n1> n2>`

### Example:

`>stack`   
`Stack Empty`   
`>1 2 3`   
`>stack`   
`2       [         3]=[0x00000003]`   
`1       [         2]=[0x00000002]`   
`0       [         1]=[0x00000001]`   
`>over stack`   
`3       [         2]=[0x00000002]`   
`2       [         3]=[0x00000003]`   
`1       [         2]=[0x00000002]`   
`0       [         1]=[0x00000001]`   
`>`   

### See also:

[`pick`](https://github.com/boredowl-public/K4/wiki/Word---over)  To duplicate nth item on stack.
[`roll`](https://github.com/boredowl-public/K4/wiki/Word---roll)  To rotate the nth item down the stack to the top.  
[`rot`]([rot](https://github.com/boredowl-public/K4/wiki/Word---rot) To rotate the top 3 numbers on the stack.  
