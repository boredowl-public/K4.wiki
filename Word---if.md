# if

Tests condition and executes code if true, once completed, execution resumes at the next `then` word in the thread. If false, execution jumps to the next `else` or `then` word in the thread.

This word can only be compiled.

### Stack Notation

`<bool> ->`

### Example:

`>: test5 5 = if `      
`|       ." is five\n" .`      
`|else`      
`|       ." isn't five\n" .`      
`|then ;`      
`>`      
`>5 test5`      
`is five`      
`>10 test5`      
`isn't five`      
`>`      

### See also:

[`then`](https://github.com/boredowl-public/K4/wiki/Word---then)    
[`else`](https://github.com/boredowl-public/K4/wiki/Word---else)    
[`ifz`](https://github.com/boredowl-public/K4/wiki/Word---ifz)    
[`ifnz`](https://github.com/boredowl-public/K4/wiki/Word---ifnz)       
[`=`](https://github.com/boredowl-public/K4/wiki/Word---=)    