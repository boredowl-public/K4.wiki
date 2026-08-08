# bit+

Set one bit in a K4 integer. The bit index is zero-based: bit 0 is the least-significant bit.

### Stack Notation

`( value bit-index -- result )`

The result is equivalent to `value or (1 << bit-index)`. The original value and index are consumed; no memory location is modified.

### Example

```k4
0 7 bit+ .x
```

This prints `0x80`.

In the current source, the mask is formed from a C++ `int` literal. Use bit indices `0..30` for defined portable behavior. Supporting higher `impl_t` bits requires the mask expression to use `impl_t`.

### See also

[`bit-`](https://github.com/boredowl-public/K4/wiki/Word---bitclr), [`bit~`](https://github.com/boredowl-public/K4/wiki/Word---bittgl), [`or`](https://github.com/boredowl-public/K4/wiki/Word---or), [`<<n`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)n)
