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

The example demonstrates how a vocabulary foo is created (`vocab foo`), how the vocabularies are listed (`vocabs`) and how setvocab sets the default vocabulary to `foo`. Notice that the system prompt becomes `foo>` when a named vocabulary other than the system root vocabulary is selected.

### See also: