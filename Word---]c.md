# ]c

Pop a number of characters (bytes) from the stack and then a memory address. Calculates the memory address that many characters ahead of the given address and pushes it.

Allows for byte array indexing and string lookup.

### Stack Notation

`<address> <n> ] -> <address+n(bytes)>`   

### Example:

`>." ABCDEFGHIJK"`      
`>$> .`      
`ABCDEFGHIJK>`      
`>$> 3 ]c fetch emit `      
`D>
`>$> 4 ]c .s`      
`EFGHIJK>`      
`>`      
`>\Z $> 4 ]c !c $> .s`     
`ABCDZFGHIJK>`    

The example puts the string 'ABCDEFGHIJK' into the system StringBuffer.    
Then the address of the StringBuffer `$>` is added to 3 characters (the fourth character in the string counting from 0). That character is loaded and emitted as a character and we get `D` printed as expected. Then we repeat calculating the address of the fifth character (`E`) and using that address to print the string from that location: `EFGHIJK`. 

The final line stores the character `Z` at the position of the original `E` and prints the modified full string.        

### See also:

]
fetch
!c
$>

