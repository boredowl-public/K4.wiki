# >>n

Shift a K4 integer right by a supplied number of bits. The shift count is on top of the value.

### Stack Notation

`( value bit-count -- shifted-value )`

### Example

```k4
64 3 >>n .
```

This prints `8`.

The shift count must be non-negative and smaller than the number of bits reported by `impl`. For portable results, use a non-negative value; right-shifting a negative signed value follows the target C++ compiler's behavior.

### See also

[`>>`](https://github.com/boredowl-public/K4/wiki/Word---(greater)(greater)), [`<<n`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)n), [`impl`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-impl)
