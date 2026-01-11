# !c

Using the tos as an address, and the tos-1 as a byte, store the byte at the address

### Stack Notation

`<byte> <addr> ->`

### Example:

`>(* save \@ in the first byte of StringBuffer *)`   
`>\@ $> !c`   
`>clear`   
`>(* Retrieve the first byte of StringBuffer and emit it *)`   
`>$> @c emit`   
`@>`   

### See also:

[@c](https://github.com/boredowl-public/K4/wiki/Word---@c)