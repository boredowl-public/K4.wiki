# until

Close a compiled `begin ... until` loop. At run time it consumes a flag and jumps back to `begin` while that flag is zero; a non-zero flag exits the loop.

### Stack Notation

`( flag -- )`

### Example

```k4
: countdown begin dup . 1 - dup 0 = until drop ;
3 countdown
```

This prints `321` and exits when `=` produces true.

`until` is compile-only and must match an open `begin`. Because the condition is tested at the end, the loop body always runs at least once.

### See also

[`begin`](https://github.com/boredowl-public/K4/wiki/Word---begin), [`while`](https://github.com/boredowl-public/K4/wiki/Word---while), [`repeat`](https://github.com/boredowl-public/K4/wiki/Word---repeat)
