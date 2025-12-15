# swap

swap - The two items at the top of stack are duplicated. There must be at least two items or a stack exception is thrown

### Stack Notation

`n2 n1 -> n1 n2`

### Example:

`>45`  
`>67`  
`>stack`  
`1       [        67]=[0x00000043]`  
`0       [        45]=[0x0000002d]`  
`>swap`  
`>stack`  
`1       [        45]=[0x0000002d]`  
`0       [        67]=[0x00000043]`  
`>`  

1. The values 45 and 67 are pushed on the stack.  
2. Using the word stack the stack is printed showing it has two values 45 and 67 - which is tos.  
3. `swap` is executed.  
4. Using the word stcak the stack is printed showing it still has two values, on 43 is now at tos.  

### See also:

[stack](https://github.com/boredowl-public/K4/wiki/Word---stack)