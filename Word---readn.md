# readn

Read up to a requested number of bytes from an open read file into memory.

### Stack Notation

`<read-file> <destination-address> <maximum-bytes> readn -> <bytes-read>`

### Example

`>." DATA.TXT" openr constant input`  
`>input $> 32 readn .`  
`>input closer`

The result is the number of bytes actually copied. It can be smaller than the requested maximum at end of file. A subsequent read continues from the current file position.

### Notes

The destination must provide writable space for the requested number of bytes. K4 does not bounds-check the supplied address. `readn` copies raw bytes and does not add a terminating zero.

On muEDDIE, an invalid or closed read descriptor returns the platform read-failure value. SD-card read errors may return the number of bytes copied before the failure.

### See also

[`openr`](https://github.com/boredowl-public/K4/wiki/Word---openr), [`readd`](https://github.com/boredowl-public/K4/wiki/Word---readd), [`closer`](https://github.com/boredowl-public/K4/wiki/Word---closer), [`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater))