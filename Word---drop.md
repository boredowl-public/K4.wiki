# drop

Remove and discard the value on top of the data stack.

### Stack Notation

`( x -- )`

### Example

```k4
10 20 drop .
```

This prints `10`: `drop` discards `20`, which was TOS.

Executing `drop` with an empty data stack reports stack underflow.

### See also

[`clear`](https://github.com/boredowl-public/K4/wiki/Word---clear), [`dup`](https://github.com/boredowl-public/K4/wiki/Word---dup), [`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack)
