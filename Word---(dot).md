# . (dot)

Prints the top of stack using best possible guess at type and format.   

Rules:   
1. If with no other information, the value is printed as a decimal number (use `.x` for hexadecimal output).  
2. If tos qualifies as a string it will be printed as a string. It's a string if:   
    It's a string literal in the dictionary, or   
    It refers to a variable with WT_STRING flag set, or   
    Its refers to the StringBuffer, InputBuffer or OutputBuffer.   

### Stack Notation

`n1 ->`. (the tos is lost after printing)

### Example:

`>12345678 .`   
`12345678>`

We enter 12345678 onto the stack and immediately print it.

`>." Hello world" .`
`Hello world>`

The string 'Hello world' is put in the StringBuffer and the address of the buffer is left on the stack.  
`.` recognizes this as a string and prints it as one.

Note that `.` does not include a new line after printing the value. We often use the word declaration:

`: .r . 10 emit ;`   

To provide that functionality:

`>123 .r`   
`123`   
`>`   

### See also:

[`..` - print tos without popping](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)).   
[`.x` - print hexadecimal](https://github.com/boredowl-public/K4/wiki/Word---(dot)x). 
