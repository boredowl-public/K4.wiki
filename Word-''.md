# '' - Double tick

Given a word address on the stack, calculate its parameter address and push that onto the stack.    

_The parameter address of a word is the location where data stored by the word is kept_

### Stack Notation

`<string> -> <word>`

### Example:

`>variable bar`   
`>clear`   
`>." bar" lookup stack`   
`0       [4366829832]=[0x104488908]`   
`>'' stack`   
`0       [4366829864]=[0x104488928]`   
`>`      

We create a variable 'bar'. _For clarity the stack is then cleared_.       
Then we use `lookup` to find the address of bar in the dictionary. A stack printout gives the address 0x104488908.   
Finally, using `''` we calculate the parameter address for that word which reveals: 0x104488928. (This is the address we can fetch and store from)

### See also:

[`variable`](https://github.com/boredowl-public/K4/wiki/Word---variable)   
[`clear`](https://github.com/boredowl-public/K4/wiki/Word---clear)    
[`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack)    
[`lookup`](https://github.com/boredowl-public/K4/wiki/Word---lookup)    
