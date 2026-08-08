# then

Close a compiled `if`, `ifz`, or `ifnz` structure, with or without an `else` branch.

### Stack Notation

`( -- )`

### Example

```k4
: positive 0 > if ." positive" . then ;
```

At compilation time, `then` resolves the outstanding conditional or `else` jump so execution continues immediately after the structure. An unmatched `then` reports a compilation error. Outside compilation, the current implementation treats `then` as a no-op.

### See also

[`if`](https://github.com/boredowl-public/K4/wiki/Word---if), [`ifz`](https://github.com/boredowl-public/K4/wiki/Word---ifz), [`ifnz`](https://github.com/boredowl-public/K4/wiki/Word---ifnz), [`else`](https://github.com/boredowl-public/K4/wiki/Word---else)
