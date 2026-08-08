# r@

Copy the top return-stack value to the data stack without removing it from the return stack.

### Stack Notation

Data stack: `( -- x )`

Return stack: `( R: x -- x )`

### Example

```k4
42 >r
r@ .
r< drop
```

This prints `42`. The later `r< drop` is required because `r@` preserved the return-stack value.

Executing `r@` with an empty return stack reports return-stack underflow.

### See also

[`>r`](https://github.com/boredowl-public/K4/wiki/Word---(greater)r), [`r<`](https://github.com/boredowl-public/K4/wiki/Word---r(less)), [`rstack`](https://github.com/boredowl-public/K4/wiki/Word---rstack)
