# >r

Move the value on top of the data stack to the return stack.

### Stack Notation

Data stack: `( x -- )`

Return stack: `( R: -- x )`

### Example

```k4
42 >r
r@ .
r< .
```

Both print operations display `42`. `r@` copies the return-stack value; `r<` then removes it.

K4 control structures also use the return stack. Every value placed there with `>r` must be removed in a balanced way before execution crosses a control-structure boundary. Data-stack underflow or return-stack overflow is reported as an error.

### See also

[`r<`](https://github.com/boredowl-public/K4/wiki/Word---r(less)), [`r@`](https://github.com/boredowl-public/K4/wiki/Word---r@), [`rstack`](https://github.com/boredowl-public/K4/wiki/Word---rstack)
