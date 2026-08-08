# allotc

Reserve at least a supplied number of bytes after the most recently created dictionary word. The allocation is rounded upward to the alignment of a native K4 integer cell.

### Stack Notation

`( byte-count -- end-address )`

The returned address is the first free address after the allocation, not the base address of the created word.

### Example

```k4
create buffer
allotable
12 allotc drop
allotable - .
```

This prints the number of bytes actually reserved: `12` where the native cell alignment divides 12 exactly, or the next aligned size otherwise. `drop` discards the returned end address.

For a byte count less than or equal to zero, `allotc` reserves no space and returns the unchanged end address. The allocated storage is not explicitly initialised. Use `allotable` to check the remaining dictionary capacity.

### See also

[`create`](https://github.com/boredowl-public/K4/wiki/Word---create), [`allotn`](https://github.com/boredowl-public/K4/wiki/Word---allotn), [`allotable`](https://github.com/boredowl-public/K4/wiki/Word---allotable), [`]c`](https://github.com/boredowl-public/K4/wiki/Word---]c), [`@c`](https://github.com/boredowl-public/K4/wiki/Word---@c), [`!c`](https://github.com/boredowl-public/K4/wiki/Word---!c)
