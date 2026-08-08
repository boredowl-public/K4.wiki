# >>

Shift a K4 integer right by one bit. This is equivalent to the source expression `value >> 1` using the target's signed `impl_t` type.

### Stack Notation

`( value -- shifted-value )`

### Example

```k4
8 >> .
```

This prints `4`.

For portable results, use non-negative values. Right-shifting a negative signed value follows the target C++ compiler's behavior.

### See also

[`<<`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)), [`>>n`](https://github.com/boredowl-public/K4/wiki/Word---(greater)(greater)n), [`impl`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-impl)
