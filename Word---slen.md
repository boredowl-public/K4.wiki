# slen

Push the length of the string addressed by the top of stack. Unlike `strlen`, `slen` preserves the original stack item. If the item is not recognised as a K4 string, it pushes zero instead of reporting an error.

### Stack Notation

`( string-address -- string-address length )`

For a non-string value: `( value -- value 0 )`.

### Example

```k4
." Kairos" slen .
```

This prints `6` and leaves the string address on the stack.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`strlen`](https://github.com/boredowl-public/K4/wiki/Word---strlen), [`"?`](https://github.com/boredowl-public/K4/wiki/Word---(double_quote)(question_mark))
