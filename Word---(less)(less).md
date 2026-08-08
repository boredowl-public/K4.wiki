# <<

Shift a K4 integer left by one bit. This is equivalent to the source expression `value << 1` using the target's signed `impl_t` type.

### Stack Notation

`( value -- shifted-value )`

### Example

```k4
5 << .
```

This prints `10`.

For portable results, use non-negative values whose shifted result remains representable by the target K4 integer type.

### See also

[`>>`](https://github.com/boredowl-public/K4/wiki/Word---(greater)(greater)), [`<<n`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)n), [`impl`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-impl)
