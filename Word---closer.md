# closer

Close a read-file descriptor.

### Stack Notation

`<read-file> closer ->`

### Example

`>." DATA.TXT" openr constant input`  
`>input $> 32 readn .`  
`>input closer`

### Notes

Closing releases the descriptor for reuse. The word does not return a status value. On muEDDIE, an invalid or already-closed read descriptor is ignored.

Read and write descriptors are separate. Use `closer` only for a descriptor returned by `openr`; use `closew` for one returned by `openw`.

### See also

[`openr`](https://github.com/boredowl-public/K4/wiki/Word---openr), [`readn`](https://github.com/boredowl-public/K4/wiki/Word---readn), [`readd`](https://github.com/boredowl-public/K4/wiki/Word---readd), [`closew`](https://github.com/boredowl-public/K4/wiki/Word---closew)