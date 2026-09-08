# write

Write a requested number of bytes from memory to an open write file and report success.

### Stack Notation

`<write-file> <source-address> <byte-count> write -> <success?>`

### Example

`>false ." LOG.TXT" openw constant output`  
`>output ." Hello" 5 write .`  
`>output closew`

This writes the five bytes in `Hello` and prints true when the platform accepts the write. A subsequent write continues from the current file position.

### Notes

The source address and byte count are unchecked. The current K4 implementation writes a zero byte at `source-address + byte-count` before invoking the platform writer, so the source must be writable and must include room for that extra byte.

On muEDDIE, writes are sequential and may remain buffered until a sector is complete or the file is closed. Call `closew` to flush the last buffered sector and update the directory entry. A false result indicates an invalid or closed descriptor, full storage, or another SD-card write failure.

### See also

[`openw`](https://github.com/boredowl-public/K4/wiki/Word---openw), [`closew`](https://github.com/boredowl-public/K4/wiki/Word---closew), [`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater))