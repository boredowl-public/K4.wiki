# ->

Copy a recognised K4 string into StringBuffer and push the address of StringBuffer.

### Stack Notation

`( source-address -- string-buffer-address )`

### Example

```k4
." Hello" -> .s
```

This copies the recognised string to StringBuffer, leaves `$>` as the result, and prints `Hello`.

Before copying, `->` checks the source with K4's normal string-recognition rules. Sources include K4 string literals, string variables, and addresses within StringBuffer, InputBuffer, OutputBuffer, or BlockBuffer. An unrecognised address reports `Stack is not a string`.

The copy is limited to `MAXSTR` bytes. Because StringBuffer is shared working storage, a later string-producing operation may replace the copied text.

### See also

[`!->`](https://github.com/boredowl-public/K4/wiki/Word---!-(greater)), [`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater)), [`$@`](https://github.com/boredowl-public/K4/wiki/Word---$@), [`System Buffers`](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words#system-buffers), [`"?`](https://github.com/boredowl-public/K4/wiki/Word---(double_quote)(question_mark))
