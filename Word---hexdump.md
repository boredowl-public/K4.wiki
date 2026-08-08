# hexdump

Display raw memory as hexadecimal bytes. `hexdump` reads the requested number of bytes starting at an address and prints the address and byte values, with 16 bytes per complete output row and a printable-character representation at the end of each complete row.

### Stack Notation

`( address byte-count -- )`

Both inputs are consumed. The address and byte count must describe readable memory; K4 does not validate the memory range before reading it.

### Example

```k4
variable sample drop
0x41424344 sample store
sample 8 hexdump
```

This displays the eight bytes beginning at `sample`. Byte order and the bytes beyond the stored K4 value depend on the target platform and surrounding storage.

### See also

[`longdump`](https://github.com/boredowl-public/K4/wiki/Word---longdump), [`allotc`](https://github.com/boredowl-public/K4/wiki/Word---allotc)
