# loop+

Close a counted `do ... loop+` structure. After each body execution, consume an increment from the data stack, add it to the current loop index, and repeat while the new index is less than the limit.

### Stack Notation

`( increment -- )`

### Example

```k4
: evens 10 0 do I . 2 loop+ ;
evens
```

This prints `02468`.

The termination comparison is `new-index >= limit`, so this implementation is intended for positive increments toward an upper limit. Zero or negative increments can prevent termination. `loop+` must match an open `do`.

### See also

[`do`](https://github.com/boredowl-public/K4/wiki/Word---do), [`loop`](https://github.com/boredowl-public/K4/wiki/Word---loop), [`leave`](https://github.com/boredowl-public/K4/wiki/Word---leave), [`I`](https://github.com/boredowl-public/K4/wiki/Word---I)
