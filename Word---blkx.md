# blkx

Execute the text in the block buffer immediately.

### Stack Notation

` -> ..`

### Example:

`>." 1 2 + ."`   
`>$> .`   
`1 2 + .>$> blk& strcpy`   
`>blk& .  `   
`1 2 + .>blkx`   
`3>`   

The k4 statement `1 2 + .` is put in the StringBuffer. The contents of the StringBuffer is displayed, then the StringBuffer is copied to the BlockBuffer using `strcpy` - the contents of the block buffer is displayed and is the original statement. `blkx` then executes the BlockBuffer and the result of the statement `3` is printed.

### See also: