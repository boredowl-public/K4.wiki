# `*>>r`

**Stack effect** `( a b n -- y )`

Multiply and shift with rounding to nearest. For n > 0, add 2^(n − 1) to the product before the arithmetic shift. Exact ties round toward positive infinity. The last example converts a temperature intermediate to hundredths of a degree.

The product uses twice the signed cell width. The result retains the low bits of one cell if it overflows.

The shift count must be in the range 0 to `impl` − 1 (0 to 31 on UniProbe). Zero leaves the product unchanged. Other counts outside the range raise `InvalidArg`.

### Examples

```forth
-3 1 1 *>>r -1 = assert
3 1 1 *>>r 2 = assert
128422 5 8 *>>r 2508 = assert
```

[Fixed-point arithmetic](Fixed-point-arithmetic) · [K4 word index](K4-Index-of-words)
