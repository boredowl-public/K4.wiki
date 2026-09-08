# openr

Open an existing file for sequential reading and return its read-file descriptor.

### Stack Notation

`<filename> openr -> <read-file>`

### Example

`>." DATA.TXT" openr constant input`  
`>input closer`

### Notes

The filename must be a valid K4 string. Failure to open the file reports an execution error; this includes a missing file, unavailable filesystem, invalid filename, or exhaustion of the platform's read-file descriptors.

On muEDDIE, the filesystem is an SD card using FAT16 or FAT32. Only files in the root directory with 8.3 short names are supported. Up to eight read files can be open at once. Reading is sequential; there is no seek operation.

A read descriptor is valid until it is passed to `closer`. Read and write descriptors use separate pools.

### See also

[`filesys?`](https://github.com/boredowl-public/K4/wiki/Word---filesys(question_mark)), [`file?`](https://github.com/boredowl-public/K4/wiki/Word---file(question_mark)), [`readn`](https://github.com/boredowl-public/K4/wiki/Word---readn), [`readd`](https://github.com/boredowl-public/K4/wiki/Word---readd), [`closer`](https://github.com/boredowl-public/K4/wiki/Word---closer)