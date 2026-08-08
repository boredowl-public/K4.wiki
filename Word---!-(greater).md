# !->

Copy bytes from an unchecked source address into StringBuffer and push the address of StringBuffer.

### Stack Notation

`( source-address -- string-buffer-address )`

### Example

```k4
." Hello" !-> .s
```

This copies from the supplied address to StringBuffer and prints `Hello`.

Unlike `->`, `!->` deliberately bypasses K4 string recognition. It must be used only when the caller already knows that the source is readable and contains suitable null-terminated text.

The current fixed-width copy routine reads across a `MAXSTR`-byte source span even after encountering the first null. An arbitrary, short, or protected memory address can therefore cause an invalid read or processor fault. Use checked `->` whenever the source is a normal K4 string.

StringBuffer is shared working storage, so a later string-producing operation may replace the copied text.

### See also

[`->`](https://github.com/boredowl-public/K4/wiki/Word----(greater)), [`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater)), [`System Buffers`](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words#system-buffers), [`"?`](https://github.com/boredowl-public/K4/wiki/Word---(double_quote)(question_mark))
