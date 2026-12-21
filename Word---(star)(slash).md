# `*/`

**Stack effect** `( a b d -- q )`

Divide a full-width product by a signed divisor. Compute (a × b) / d, truncating toward zero. A zero divisor raises `InvalidArg`. In the first example the product exceeds a signed 32-bit cell, but the quotient fits.

The product uses twice the signed cell width. The result retains the low bits of one cell if it overflows.

### Examples

```forth
100000 100000 100 */ 100000000 = assert
-7 5 3 */ -11 = assert
```

[Fixed-point arithmetic](Fixed-point-arithmetic) · [K4 word index](K4-Index-of-words)
