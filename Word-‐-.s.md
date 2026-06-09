# .s

Print a string given a memory address. The end of string is marked by '\0' byte.

This word differs from '.' in that it is a raw output. The memory is printed directly to the output bypassing the OutputBuffer. This means that buffer redirection does not work with this form of output.

The main advantage of '.s' is that it prints strings of any length. The OutputBuffer is used for other forms of '.' words and this has a finite length. Specifically the OutputBuffer is smaller that the BlockBuffer so using `blk& .` may truncate the block output whereas `blk& .s` is guaranteed to print the whole string.

### Stack Notation

`addr ->`

### Example:

`$> .s` - prints the StringBuffer direct to console.    
`blk& .s` - prints the block buffer direct to console.

