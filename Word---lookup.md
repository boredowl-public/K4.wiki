# lookup

Given a string address on the stack, look it up in the dictionary and push the word address that is found. If the string is not found in the dictionary, zero is pushed to the stack.    

_Note that it is the address of the word that is pushed, not its parameter field. Use `''` to calculate the parameter field from the word address_

### Stack Notation

`<string> -> <word>`

### Example:

`>." z" lookup`     
`>stack`     
`0       [         0]=[0x00000000]`     
`>clear`     
`>." lookup" lookup `     
`>stack`     
`0       [4339002936]=[0x1029fee38]`      

In the first instance we provide the string 'z' and attempt to look it up. The result is 0 on the stack since there is no 'z' in the dictionary.    

In the second instance we use lookup to look itself up. Of course there is an answer and an address is seen on the stack.    


### See also:

[`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack)
