# <<n

Shift a K4 integer left by a supplied number of bits. The shift count is on top of the value.

### Stack Notation

`( value bit-count -- shifted-value )`

### Example

```k4
3 4 <<n .
```

This prints `48`.

The shift count must be non-negative and smaller than the number of bits reported by `impl`. For portable results, use a non-negative value whose shifted result remains representable by the target K4 integer type.

### See also

[`<<`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)), [`>>n`](https://github.com/boredowl-public/K4/wiki/Word---(greater)(greater)n), [`impl`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-impl)
