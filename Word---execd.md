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

For a compiled definition, `execd` walks a bounded initial portion of its execution entries. It reports referenced words, numeric and string literals, and jump offsets without executing the definition. If more than six entries are present, `....` indicates that further entries were omitted from the diagnostic.

```k4
: add-two 2 + ;
execd add-two
```

This reports the literal `2` followed by the referenced `+` word.

`execd` is a development diagnostic and its textual format is not a stable program interface.

### See also

[`wordd`](https://github.com/boredowl-public/K4/wiki/Word---wordd), [`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`execute`](https://github.com/boredowl-public/K4/wiki/Word---execute)
