# closew

Close a write-file descriptor.

### Stack Notation

`<write-file> closew ->`

### Example

`>false ." LOG.TXT" openw constant output`  
`>output ." Hello" 5 write .`  
`>output closew`

### Notes

Closing releases the descriptor for reuse. The word does not return a status value.

On muEDDIE, `closew` flushes the final buffered SD-card sector and updates the file's starting cluster and length in its directory entry. Data from the last partial sector and the final file size are not fully committed until the file is closed. An invalid or already-closed write descriptor is ignored.

Read and write descriptors are separate. Use `closew` only for a descriptor returned by `openw`; use `closer` for one returned by `openr`.

### See also

[`openw`](https://github.com/boredowl-public/K4/wiki/Word---openw), [`write`](https://github.com/boredowl-public/K4/wiki/Word---write), [`closer`](https://github.com/boredowl-public/K4/wiki/Word---closer)