# else

Separate the true and false branches of a compiled `if`, `ifz`, or `ifnz` structure.

### Stack Notation

`( -- )`

### Example

```k4
: sign 0 < if ." negative" . else ." non-negative" . then ;
```

At compilation time, `else` resolves the preceding conditional jump and creates an unconditional jump over the false branch. It must follow an unmatched conditional and must ultimately be closed by `then`.

### See also

[`if`](https://github.com/boredowl-public/K4/wiki/Word---if), [`ifz`](https://github.com/boredowl-public/K4/wiki/Word---ifz), [`ifnz`](https://github.com/boredowl-public/K4/wiki/Word---ifnz), [`then`](https://github.com/boredowl-public/K4/wiki/Word---then)
