# begin

Mark the start of a compiled indefinite loop. Close it with `until`, or pair it with `while ... repeat`.

### Stack Notation

`( -- )`

### Example

```k4
: countdown begin dup . 1 - dup 0 = until drop ;
3 countdown
```

This prints `321`. `begin` itself has no run-time stack effect; it records the target to which the closing loop word may jump.

`begin` is compile-only. A definition cannot be completed while its loop marker remains unmatched.

### See also

[`until`](https://github.com/boredowl-public/K4/wiki/Word---until), [`while`](https://github.com/boredowl-public/K4/wiki/Word---while), [`repeat`](https://github.com/boredowl-public/K4/wiki/Word---repeat)
