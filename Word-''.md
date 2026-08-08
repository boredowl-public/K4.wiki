# '' (double tick)

Convert a K4 word-header address already on the data stack to the address of that word's parameter field. This is the dynamic, address-taking counterpart of `'` (tick).

### Stack Notation

`( word-address -- parameter-address )`

### Example

```k4
variable sample drop
123 sample store
addr sample '' fetch .
```

This prints `123`. `addr sample` pushes the address of the `sample` dictionary header; `''` replaces it with the parameter-field address that `fetch` reads.

The header can instead be obtained dynamically. For example:

```k4
." sample" lookup '' fetch .
```

Use `''` with a word-header address produced by words such as `addr`, `lookup`, or `follow`. When the name is written directly in the input, the shorter form is:

```k4
' sample
```

The parameter address is not the word-header address expected by `execute`, `?flags`, or `wordd`. Every word has an initial `impl_t` parameter field; storage added with `allotn` or `allotc` follows it.

Built-in words may reside in flash or read-only memory. Their parameter fields can be addressed and read, but attempting to modify read-only storage can fail or cause a processor fault.

### See also

[`'`](https://github.com/boredowl-public/K4/wiki/Word---(tick)), [`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`lookup`](https://github.com/boredowl-public/K4/wiki/Word---lookup), [`follow`](https://github.com/boredowl-public/K4/wiki/Word---follow), [`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch), [`store`](https://github.com/boredowl-public/K4/wiki/Word---store)
