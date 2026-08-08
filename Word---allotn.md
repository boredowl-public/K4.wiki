# allotn

Reserve space for a supplied number of native K4 integer cells after the most recently created dictionary word.

### Stack Notation

`( count -- end-address )`

The returned address is the first free address after the allocation, not the base address of the created word.

### Example

```k4
create values
3 allotn drop
42 values 3 ] store
values 3 ] fetch .
```

This reserves three additional native cells and prints `42` after storing and fetching through an indexed address. `drop` discards the returned end address.

`count` must be non-negative. A zero count leaves the dictionary position unchanged; the current implementation does not reject a negative count and would move the allocation pointer backwards. The allocated storage is not explicitly initialised. Use `allotable` to check the remaining dictionary capacity.

### See also

[`create`](https://github.com/boredowl-public/K4/wiki/Word---create), [`allotc`](https://github.com/boredowl-public/K4/wiki/Word---allotc), [`allotable`](https://github.com/boredowl-public/K4/wiki/Word---allotable), [`]`](https://github.com/boredowl-public/K4/wiki/Word---]), [`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch), [`store`](https://github.com/boredowl-public/K4/wiki/Word---store)
