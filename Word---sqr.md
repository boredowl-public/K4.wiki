# `sqr`

**Stack effect** `( x -- y )`

Square a signed cell. Compute x × x. On a 32-bit target the largest magnitude whose square fits a signed cell is 46,340. Use `sqr>>` when scaling a larger square down.

The product uses twice the signed cell width. The result retains the low bits of one cell if it overflows.

### Examples

```forth
-12 sqr 144 = assert
0 sqr 0 = assert
```

[Fixed-point arithmetic](Fixed-point-arithmetic) · [K4 word index](K4-Index-of-words)
