# openw

Create or open a file for sequential writing and return its write-file descriptor.

### Stack Notation

`<append?> <filename> openw -> <write-file>`

### Example

`>false ." LOG.TXT" openw constant output`  
`>output ." Started\n" 8 write .`  
`>output closew`

The Boolean below the filename selects the mode. False creates a new file or truncates an existing file. True appends to an existing file; if the file does not exist, a new one is created.

### Notes

The filename must be a valid K4 string. Failure to open the file reports an execution error; this includes an unavailable filesystem, invalid filename, full directory or storage, or exhaustion of the platform's write-file descriptors.

On muEDDIE, the filesystem is an SD card using FAT16 or FAT32. Only files in the root directory with 8.3 short names are supported. Up to eight write files can be open at once. Writing is sequential; there is no seek operation.

Always use `closew` after writing so buffered data and the final file size are committed to the filesystem. Read and write descriptors use separate pools.

### See also

[`filesys?`](https://github.com/boredowl-public/K4/wiki/Word---filesys(question_mark)), [`file?`](https://github.com/boredowl-public/K4/wiki/Word---file(question_mark)), [`write`](https://github.com/boredowl-public/K4/wiki/Word---write), [`closew`](https://github.com/boredowl-public/K4/wiki/Word---closew)