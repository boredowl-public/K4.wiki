# bit~

Toggle one bit in a K4 integer. The bit index is zero-based: bit 0 is the least-significant bit. A clear selected bit becomes set, while a set selected bit becomes clear.

### Stack Notation

`( value bit-index -- result )`

The result is equivalent to `value xor (1 << bit-index)`. The original value and index are consumed; no memory location is modified.

### Example

```k4
0x10 4 bit~ .x
0 4 bit~ .x
```

The first operation prints `0`; the second prints `0x10`.

The bit index must be between 0 and one less than the number of bits reported by `impl`. An index outside that range produces an invalid-argument error. The operation supports the complete K4 integer width, including the highest bit.

### See also

[`bit+`](https://github.com/boredowl-public/K4/wiki/Word---bitset), [`bit-`](https://github.com/boredowl-public/K4/wiki/Word---bitclr), [`xor`](https://github.com/boredowl-public/K4/wiki/Word---xor), [`<<n`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)n)
