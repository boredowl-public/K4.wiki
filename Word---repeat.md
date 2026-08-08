# repeat

Close a compiled `begin ... while ... repeat` loop. It jumps unconditionally back to `begin`; the associated `while` test controls when execution exits beyond `repeat`.

### Stack Notation

`( -- )`

### Example

```k4
: countdown begin dup 0 > while dup . 1 - repeat drop ;
3 countdown
```

This prints `321`.

`repeat` is compile-only and must match both an open `begin` and its `while`. It resolves the forward exit jump and the backward loop jump at compilation time.

### See also

[`begin`](https://github.com/boredowl-public/K4/wiki/Word---begin), [`while`](https://github.com/boredowl-public/K4/wiki/Word---while), [`until`](https://github.com/boredowl-public/K4/wiki/Word---until)
