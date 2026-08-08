# 0-

Arithmetically negate the integer on top of the data stack. `0-` replaces the value with the result of subtracting it from zero.

### Stack Notation

`( n -- -n )`

### Examples

```k4
7 0- .
```

This prints `-7`.

```k4
-12 0- .
```

This prints `12`. Applying `0-` to zero leaves zero.

`0-` operates on a K4 integer; it is not Boolean negation. Use `not` to exchange true and false, or `~` to invert every bit of an integer.

As with signed integer negation generally, the most-negative value of the implementation has no positive counterpart representable in the same integer width.

### See also

[`-`](https://github.com/boredowl-public/K4/wiki/Word----(minus)), [`not`](https://github.com/boredowl-public/K4/wiki/Word---not), [`~`](https://github.com/boredowl-public/K4/wiki/Word---~), [`impl`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-impl)
