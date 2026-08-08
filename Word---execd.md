# execd

Print diagnostic information about how a named K4 word executes. `execd` reads the next token as the word name and does not use or change the data stack.

### Stack Notation

`( -- )`

The general form is:

```k4
execd word-name
```

For a built-in word, `execd` identifies it as built-in and prints its dictionary address and name:

```k4
execd state
```

The output begins with `Execution debug` followed by the built-in-word report. Exact addresses vary between builds and executions.

The implementation is also intended to walk the initial execution entries of a compiled definition, reporting referenced words, literals, strings, and jumps. In the current source that path is offset by one parameter cell and can interpret literal data as a word address, causing a processor fault. Until the walker is corrected, use `execd` only with built-in words; use `wordd` to inspect compiled definitions safely.

`execd` is a development diagnostic and its textual format is not a stable program interface.

### See also

[`wordd`](https://github.com/boredowl-public/K4/wiki/Word---wordd), [`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`execute`](https://github.com/boredowl-public/K4/wiki/Word---execute)
