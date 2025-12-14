# setvocab

`setvocab <name>`  

### Stack Notation

` -> `

### Example:

`>vocabs`  
`               _::    193 words  (current)`  
`>vocab foo`  
`>vocabs`  
`               _::    193 words  (current)`  
`             foo::      0 words`  
`>setvocab foo`  
`foo>vocabs`  
`               _::    193 words`  
`             foo::      0 words  (current)`  
`foo>`  

...

### See also: