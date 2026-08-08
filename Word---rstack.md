# rstack

Display the return-stack exception state and every current return-stack value without changing either stack.

### Stack Notation

Data stack: `( -- )`

Return stack: `( R: ... -- ... )`

### Example

```k4
42 >r
rstack
r< .
```

`rstack` displays the return-stack status and its value `42`; `r< .` then proves that the value was preserved by printing it.

The return stack is also used internally by K4 control structures. Values transferred with `>r` must be removed in a balanced way so that they do not interfere with those structures.

### See also

[`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack), [`>r`](https://github.com/boredowl-public/K4/wiki/Word---(greater)r), [`r<`](https://github.com/boredowl-public/K4/wiki/Word---r(less)), [`r@`](https://github.com/boredowl-public/K4/wiki/Word---r@), [`quit`](https://github.com/boredowl-public/K4/wiki/Word---quit)
