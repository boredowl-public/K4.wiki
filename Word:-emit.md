# \(c\) emit

output a single character. \(c\) is a number which may be ascii or unicode, depending on your output terminal encoding. Character constants may also be used.

### Stack Notation

` <c> ->`

### Example:

`>\A emit`   
`A>`   
`>10 emit`
  
`>`

The first emit uses the character constant `\\A` and emits just A. The second uses the code (10) for a new line and creates a blank line.