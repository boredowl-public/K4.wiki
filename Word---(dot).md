# . (dot)

Prints the top of stack using best possible guess at type and format.


### Stack Notation

`n1 ->`. (the tos is lost after priting)

### Example:

`>12345678 .`   
`12345678>`

We enter 12345678 onto the stack and immediately print it.

>." Hello world" .
Hello world>

The string 'Hello world' is put in the StringBuffer and the address of the buffer is left on the stack.  
`.` recognizes this as a string and prints it as one.

### See also:

[`..` - print tos without popping](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot))