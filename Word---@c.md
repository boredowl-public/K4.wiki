# @c

Using the tos as an address load the byte at the address and push it

### Stack Notation

`<addr> -> <byte> `

### Example:

`>(* save \@ in the first byte of StringBuffer *)`   
`>\@ $> !c`   
`>clear`   
`>(* Retrieve the first byte of StringBuffer and emit it *)`   
`>$> @c emit`   
`@>`   

### See also:

[!c](https://github.com/boredowl-public/K4/wiki/Word---!c)