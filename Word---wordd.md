# wordd

Print the internal dictionary representation of a named K4 word. `wordd` is a diagnostic operation: it reads the next token as the word name and does not use or change the data stack.

### Stack Notation

`( -- )`

The general form is:

```k4
wordd word-name
```

The report includes the word address and identifier, link to the preceding dictionary word, flags byte, execution-field address and target, and parameter-field address and value. For recognised compiled definitions, literals, string literals, and variables, additional parameter information may also be printed.

### Example

```k4
: add-two 2 + ;
wordd add-two
```

This prints the dictionary header and parameter information for `add-two`. Exact addresses vary between builds and executions.

`wordd` exposes implementation details intended for development and diagnosis; its textual format is not a stable program interface.

### See also

[`execd`](https://github.com/boredowl-public/K4/wiki/Word---execd), [`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`?flags`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)flags), [`ident`](https://github.com/boredowl-public/K4/wiki/Word---ident)
