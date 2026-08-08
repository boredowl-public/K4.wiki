# bit-

Clear one bit in a K4 integer. The bit index is zero-based: bit 0 is the least-significant bit. Other bits retain their previous values.

### Stack Notation

`( value bit-index -- result )`

The result is equivalent to `value and ~(1 << bit-index)`. The original value and index are consumed; no memory location is modified.

### Example

```k4
0xff 3 bit- .x
```

This prints `0xf7`.

The bit index must be between 0 and one less than the number of bits reported by `impl`. An index outside that range produces an invalid-argument error. The operation supports the complete K4 integer width, including the highest bit.

### See also

[`bit+`](https://github.com/boredowl-public/K4/wiki/Word---bitset), [`bit~`](https://github.com/boredowl-public/K4/wiki/Word---bittgl), [`and`](https://github.com/boredowl-public/K4/wiki/Word---and), [`~`](https://github.com/boredowl-public/K4/wiki/Word---~)
