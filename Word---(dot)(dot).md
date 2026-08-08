# ..

Print the value on top of the data stack without removing it.

`..` uses the same context-sensitive formatting as `.`: a recognised K4 string is printed as text, while other values are printed as signed decimal integers. Its distinguishing feature is that the top stack value is preserved.

### Stack Notation

`( x -- x )`

### Examples

```k4
1234 ..
```

This prints `1234` and leaves `1234` on top of the stack.

```k4
." Hello" ..
```

This prints `Hello` and preserves the string address on the stack.

`..` does not append a space or newline. Use `.` for the corresponding type-aware operation that removes the printed value.

### See also

[`.`](https://github.com/boredowl-public/K4/wiki/Word---(dot)), [`..d`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)d), [`..x`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)x), [`space`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-space), [`emit`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-emit)
