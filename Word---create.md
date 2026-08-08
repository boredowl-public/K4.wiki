# create

Create a named K4 dictionary word whose run-time action is to push the address of its parameter field. `create` reads the next token as the new word's name.

### Stack Notation

When defining the word: `( -- )`

When the created word is later executed: `( -- parameter-address )`

### Example

```k4
create sample
123 sample store
sample fetch .
```

This prints `123`. Executing `sample` supplies the address consumed by `store` and `fetch`.

The created word has one native K4 parameter cell. Additional dictionary storage can be reserved immediately afterwards with `allotn` or `allotc`, and one native value can be appended with `,`.

`create` creates the word in the current vocabulary. It does not leave the new word-header address on the data stack; use `addr sample` if that address is required.

### See also

[`allotn`](https://github.com/boredowl-public/K4/wiki/Word---allotn), [`allotc`](https://github.com/boredowl-public/K4/wiki/Word---allotc), [`,`](https://github.com/boredowl-public/K4/wiki/Word---,), [`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch), [`store`](https://github.com/boredowl-public/K4/wiki/Word---store)
