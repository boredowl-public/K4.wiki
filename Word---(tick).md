# ' (tick)

Push the address of the parameter field of a named K4 word. Tick reads the next token as the word name; the name is not taken from the data stack. It is the direct, name-parsing form of parameter-address lookup.

### Stack Notation

`( -- parameter-address )`

The general form is:

```k4
' word-name
```

### Example

```k4
variable sample drop
123 sample store
' sample fetch .
```

This prints `123`. `' sample` produces the same parameter address that the variable supplies when invoked normally.

It is also equivalent to obtaining the word-header address and then applying `''`:

```k4
' sample
addr sample ''
```

Both lines leave the same parameter address on the stack. Use `'` when the word name appears directly in the input. Use `''` when the word-header address has already been obtained or is calculated at run time.

Every word has an initial `impl_t` parameter field. Storage added with `allotn` or `allotc` follows that field, and `]` or `]c` can calculate indexed addresses within such storage.

Tick returns a parameter address, not the word-header address used by words such as `execute`, `?flags`, and `wordd`. Use `addr` when the word-header address is required, or `''` to convert an existing word-header address to its parameter address.

Built-in words may reside in flash or read-only memory. Their parameter fields can be addressed and read, but attempting to modify read-only storage can fail or cause a processor fault.

### See also

[`''`](https://github.com/boredowl-public/K4/wiki/Word-''), [`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch), [`store`](https://github.com/boredowl-public/K4/wiki/Word---store), [`allotn`](https://github.com/boredowl-public/K4/wiki/Word---allotn), [`allotc`](https://github.com/boredowl-public/K4/wiki/Word---allotc)
