# .* (star-greater)

Pushes the OutputBuffer address to the stack.

Allows printing with '.' that interprets the OutputBuffer address as a string location. Also can be used by string functions to allows moving and concatenating strings;

### Stack Notation

` -> <OutputBuffer-address>`

### Examples:

### 1

`>(* Print pi into the OutputBuffer using red *)`   
`>red fpi 17 .f`   
`>(* Print the OutputBuffer using *> *) `   
`>*> .`   
`3.1415926535897931>`   


### See also:

[Tokens, Numbers and Strings](https://github.com/boredowl-public/K4/wiki/Tokens).  
[`red` (redirection)](https://github.com/boredowl-public/K4/wiki/Word---red).   
[`.*`] (Formatted Print)](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-.*)

