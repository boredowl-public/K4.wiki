# r<

Move the top return-stack value to the data stack.

### Stack Notation

Data stack: `( -- x )`

Return stack: `( R: x -- )`

### Example

```k4
42 >r
r< .
```

This prints `42` and leaves the return stack as it was before the example.

Executing `r<` with an empty return stack reports return-stack underflow.

### See also

[`>r`](https://github.com/boredowl-public/K4/wiki/Word---(greater)r), [`r@`](https://github.com/boredowl-public/K4/wiki/Word---r@), [`rstack`](https://github.com/boredowl-public/K4/wiki/Word---rstack)
