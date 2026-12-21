# `*>>`

**Stack effect** `( a b n -- y )`

Multiply and shift right by n bits. The arithmetic shift rounds down, including for negative products. Use this when the scale factor has a power-of-two denominator.

The product uses twice the signed cell width. The result retains the low bits of one cell if it overflows.

The shift count must be in the range 0 to `impl` − 1 (0 to 31 on UniProbe). Zero leaves the product unchanged. Other counts outside the range raise `InvalidArg`.

### Examples

```forth
65536 65536 8 *>> 16777216 = assert
-3 1 1 *>> -2 = assert
```

[Fixed-point arithmetic](Fixed-point-arithmetic) · [K4 word index](K4-Index-of-words)
