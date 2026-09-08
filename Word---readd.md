# readd

Read bytes from an open read file into memory until a delimiter is encountered, the maximum length is reached, or the file ends.

### Stack Notation

`<read-file> <destination-address> <maximum-bytes> <delimiter> readd -> <bytes-read>`

### Example

`>." DATA.TXT" openr constant input`  
`>input $> 80 \n readd .`  
`>input closer`

This reads one line-sized segment using newline as the delimiter and prints the number of bytes copied. The delimiter is consumed from the file, stored in the destination, and included in the returned count. A subsequent read continues after it.

### Notes

The destination must provide writable space for the maximum number of bytes. K4 does not bounds-check the supplied address. `readd` copies raw bytes and does not add a terminating zero. A delimiter value of zero behaves like `readn` and reads only by size or end of file.

On muEDDIE, an invalid or closed read descriptor returns the platform read-failure value. SD-card read errors may return the number of bytes copied before the failure.

### See also

[`openr`](https://github.com/boredowl-public/K4/wiki/Word---openr), [`readn`](https://github.com/boredowl-public/K4/wiki/Word---readn), [`closer`](https://github.com/boredowl-public/K4/wiki/Word---closer)