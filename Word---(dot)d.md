# .d

Print the integer on top of the data stack in signed decimal notation and remove it from the stack.

Unlike `.`, `.d` does not inspect the value's K4 context or attempt to print it as a string. The value is always formatted as an integer.

### Stack Notation

`( n -- )`

### Example

```k4
-12345 .d
```

This prints `-12345` and leaves the stack as it was before the number was entered.

`.d` does not append a space or newline. Use `space`, `emit`, or another output word when a separator or line ending is required.

### See also

[`..d`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)d), [`.`](https://github.com/boredowl-public/K4/wiki/Word---(dot)), [`.x`](https://github.com/boredowl-public/K4/wiki/Word---(dot)x), [`space`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-space), [`emit`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-emit)
