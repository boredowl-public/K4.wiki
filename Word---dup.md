# dup

`dup` - The top of stack is duplicated

### Stack Notation

`n1 -> n1 n1`

### Example:

`>10   `   
`>stack   `   
`0       [        10]=[0x0000000a]   `   
`>dup   `   
`>stack   `   
`1       [        10]=[0x0000000a]   `   
`0       [        10]=[0x0000000a]   `   
`>    `   

1. The value 10 is pushed on the stack.  
2. Using the word `stack` the stack is printed showing it has a single value '10'
3. `dup` is executed
4. Using the word `stack` the stack is printed showing it has two values, both 10

### See also:

[`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack)
