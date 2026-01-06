# <v

Pop the current vocabulary root from the stack.   
This word is intended to allow the vocabulary to be restored from stack or storage when the program requires. 

### Stack Notation

`<vocab-root> ->`

### Example:

`>vocab foo`  
`>vocab bar`  
`>vocabs`  
`               _::    204 words  (current)`  
`             foo::      0 words`  
`             bar::      0 words`  
`>setvocab foo`  
`foo>v>    # -- save the vocab foo on stack here`  
`foo>vocabs`     
`               _::    204 words`  
`             foo::      0 words  (current)`  
`             bar::      0 words`  
`foo>setvocab bar`  
`bar>vocabs`  
`               _::    204 words`  
`             foo::      0 words`  
`             bar::      0 words  (current)`  
`bar><v    # -- restore the vocab foo from stack here`  
`foo>vocabs`  
`               _::    204 words`  
`             foo::      0 words  (current)`  
`             bar::      0 words`  
`foo>`  

### See Also:

[`v>`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(greater))