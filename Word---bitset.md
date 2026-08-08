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

The bit index must be between 0 and one less than the number of bits reported by `impl`. An index outside that range produces an invalid-argument error. The operation supports the complete K4 integer width, including the highest bit.

### See also

[`bit-`](https://github.com/boredowl-public/K4/wiki/Word---bitclr), [`bit~`](https://github.com/boredowl-public/K4/wiki/Word---bittgl), [`or`](https://github.com/boredowl-public/K4/wiki/Word---or), [`<<n`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)n)
