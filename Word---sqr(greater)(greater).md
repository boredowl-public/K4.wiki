# `sqr>>`

**Stack effect** `( x n -- y )`

Square and shift the full product right. Compute the square before shifting. In the first example the square is 2^32. Executing `sqr` first on a 32-bit target would discard its high bit.

The product uses twice the signed cell width. The result retains the low bits of one cell if it overflows.

The shift count must be in the range 0 to `impl` − 1 (0 to 31 on UniProbe). Zero leaves the product unchanged. Other counts outside the range raise `InvalidArg`.

### Examples

```forth
-65536 3 sqr>> 536870912 = assert
7 2 sqr>> 12 = assert
```

[Fixed-point arithmetic](Fixed-point-arithmetic) · [K4 word index](K4-Index-of-words)
