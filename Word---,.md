# ,

Append one native K4 integer value to the parameter area of the most recently created dictionary word.

### Stack Notation

`( value -- )`

### Example

```k4
create sample
123 ,
sample 1 ] fetch .
```

This prints `123`. The created word's own parameter cell is element zero; `,` places the appended value in the following native cell.

`,` operates on K4's provisional extension pointer, so it must follow the dictionary word being extended. It does not return the address of the appended cell.

The current implementation reserves one extension cell when a word is registered. A single `,` uses that cell safely. Repeated comma operations advance the provisional pointer without also advancing the next-allocation pointer, so additional comma values may be overwritten by the next dictionary allocation.

### See also

[`create`](https://github.com/boredowl-public/K4/wiki/Word---create), [`allotn`](https://github.com/boredowl-public/K4/wiki/Word---allotn), [`allotc`](https://github.com/boredowl-public/K4/wiki/Word---allotc), [`]`](https://github.com/boredowl-public/K4/wiki/Word---]), [`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch)
