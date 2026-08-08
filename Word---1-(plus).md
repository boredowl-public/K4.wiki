# 1+

Increment the native K4 integer stored at an address, write the new value back to that address, and push the new value.

### Stack Notation

`( address -- incremented-value )`

### Example

```k4
variable counter drop
0 counter store
counter 1+ .
counter fetch .
```

This prints `11`: `1+` first prints the new value and `fetch` confirms that the variable itself was updated.

`1+` expects an aligned address to writable storage for a native K4 integer. It does not validate the address before reading and writing it. The stored value must remain within the representable range of the implementation.

### See also

[`1-`](https://github.com/boredowl-public/K4/wiki/Word---1--(minus)), [`variable`](https://github.com/boredowl-public/K4/wiki/Word---variable), [`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch), [`store`](https://github.com/boredowl-public/K4/wiki/Word---store)
