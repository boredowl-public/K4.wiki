# while

Test whether a compiled `begin ... while ... repeat` loop should continue. At run time it consumes a flag: non-zero continues into the loop body, while zero exits beyond `repeat`.

### Stack Notation

`( flag -- )`

### Example

```k4
: countdown begin dup 0 > while dup . 1 - repeat drop ;
3 countdown
```

This prints `321`.

`while` is compile-only, must follow an unmatched `begin`, and must be paired with `repeat`.

### See also

[`begin`](https://github.com/boredowl-public/K4/wiki/Word---begin), [`repeat`](https://github.com/boredowl-public/K4/wiki/Word---repeat), [`until`](https://github.com/boredowl-public/K4/wiki/Word---until)
