# blksz

For each K4 implementation, the block buffer has a defined size. Also lines with blocks are standardised to another smaller size

### Stack Notation

`-> <size> <line-length>`

After the operation, the value on TOS is the line length and TOS-1 is the block size.  The number of lines per block is calculated by immediately performing a division.

### Example:

`>blksz .r .r`   
`64`   
`1024`   
`>blksz / .r`   
`16`   
`>`       

The example shows that in this implementation, blocks are 1024 bytes long with 64 byte lines. Consequently dividing the output of `blksz` yields a result of 16 lines per block.

### See Also

