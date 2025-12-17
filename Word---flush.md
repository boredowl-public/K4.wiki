# flush

`flush` - ensure that any characters sent to the console are emitted to the console and not left in buffer.   

_Some implementations exist on operating systems that 'buffer' output to the console. This very often means that data gets left in the buffer and is not displayed. Usually until the system receives a new-line character. You might see this behaviour if you emit a prompting string to the user which has no line ending. The prompt might not seem to appear. `flush` guarantees the output has been output. 

### Stack Notation

` -> `

### Example:

`." Pick a number between 1 and 100: " flush`      

The string here is not terminated with a newline. On most systems, the string won't seem to appear. The `flush` word ensures it is sent out.


### See also: