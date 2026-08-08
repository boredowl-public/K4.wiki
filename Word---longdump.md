# longdump

Display raw memory as native K4 cells. `longdump` reads the requested number of `impl_t` values starting at an address and prints four values per complete output row, followed by a printable-character representation of their bytes.

### Stack Notation

`( address cell-count -- )`

Both inputs are consumed. A cell is 32 bits on a 32-bit K4 target and 64 bits on a 64-bit target; the hexadecimal output width changes accordingly. The address should be suitably aligned and the complete range must be readable.

### Example

```k4
variable sample drop
0x1234 sample store
sample 1 longdump
```

This displays one native K4 value beginning at `sample`.

The count is measured in cells, not bytes. For a byte-oriented view of the same memory, use `hexdump`.

### See also

[`hexdump`](https://github.com/boredowl-public/K4/wiki/Word---hexdump), [`allotn`](https://github.com/boredowl-public/K4/wiki/Word---allotn), [`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch)
