# stoi

Parse a string as a K4 integer token. Decimal values may begin with `+` or `-`; a value beginning with `0x` is hexadecimal.

On success, `stoi` pushes the integer followed by `true`. On failure it pushes only `false`. This makes the success flag immediately usable by a conditional.

### Stack Notation

Success: `( string-address -- value true )`

Failure: `( string-address -- false )`

### Example

```k4
." 0x123" stoi
if
    .x
else
    ." invalid number" .s
then
```

The example prints `0x123`.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`stof`](https://github.com/boredowl-public/K4/wiki/Word---stof), [`if`](https://github.com/boredowl-public/K4/wiki/Word---if), [`.x`](https://github.com/boredowl-public/K4/wiki/Word---(dot)x)
