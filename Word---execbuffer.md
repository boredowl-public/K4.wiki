# execbuffer

With a K4 expression in the StringBuffer, execute it as if it were typed.   
_With some earlier releases of K4, tthe expression had to end with a '\n' to avoid a tokeniser error._

### Stack Notation

` -> (output of expression)`

### Example:

`>." 1 2 + ." execbuffer`  
`Incomplete final token! SYMBOL`  
`>." 1 2 + .\n" execbuffer`  
`3>`   

In the first line, and expression is created that is buffered into the StringBuffer. It is better to use the second version (with '\n' appended) to avoid possible parsing errors.

### See also: