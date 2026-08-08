# loop

Close a counted `do ... loop` structure. After each body execution, increment the current loop index by one and repeat while the new index is less than the limit.

### Stack Notation

`( -- )`

### Example

```k4
: count5 5 0 do I . loop ;
```

Executing `count5` prints `01234`.

When the updated index reaches or exceeds the limit, `loop` removes the loop index and limit from the return stack and continues beyond the loop. It must match an open `do`; an unmatched `loop` reports a compilation error.

### See also

[`do`](https://github.com/boredowl-public/K4/wiki/Word---do), [`loop+`](https://github.com/boredowl-public/K4/wiki/Word---loop+), [`leave`](https://github.com/boredowl-public/K4/wiki/Word---leave), [`I`](https://github.com/boredowl-public/K4/wiki/Word---I)
