# ident

Print the identifier stored in a volatile dictionary word header and remove its address from the data stack. A vocabulary identifier is printed with a trailing `::`.

### Stack Notation

`( word-address -- )`

### Example

```k4
: sample 123 ;
addr sample ident
```

This prints `sample` without appending a newline.

`ident` checks that the address lies within K4's writable dictionary space. It reports an error for zero, an arbitrary address, or the address of a flash-resident built-in word. It does not search for a name; use `addr` or `lookup` to obtain the header address first.

### See also

[`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`lookup`](https://github.com/boredowl-public/K4/wiki/Word---lookup), [`follow`](https://github.com/boredowl-public/K4/wiki/Word---follow), [`execute`](https://github.com/boredowl-public/K4/wiki/Word---execute)
