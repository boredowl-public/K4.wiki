# execute

Execute the K4 word whose dictionary-header address is on top of the data stack. The address is removed before the selected word runs; that word then determines any further stack effect.

### Stack Notation

`( word-address -- ... )`

### Example

```k4
: sample 123 ;
addr sample execute .
```

This prints `123`: `addr` pushes the header address of `sample`, and `execute` invokes it.

`execute` expects a valid word-header address, normally obtained from `addr`, `lookup`, or dictionary traversal with `follow`. It does not accept the parameter-field address returned by `'` or `''` and does not validate an arbitrary address before dereferencing it.

### See also

[`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`lookup`](https://github.com/boredowl-public/K4/wiki/Word---lookup), [`follow`](https://github.com/boredowl-public/K4/wiki/Word---follow), [`ident`](https://github.com/boredowl-public/K4/wiki/Word---ident), [`'`](https://github.com/boredowl-public/K4/wiki/Word---(tick))
