# state

Push K4's current execution-state flags. `state` reports whether K4 is compiling a definition and whether a deferred operation is waiting to consume the next identifier.

### Stack Notation

`( -- state-flags )`

The result is a bit mask:

| Bit | Value | Meaning when set |
| --- | ---: | --- |
| 0 | `0x01` | K4 is compiling a definition. |
| 1 | `0x02` | A deferred word is waiting for the next identifier. |

The possible values are therefore `0` through `3`. Test individual conditions with `and` rather than relying on one exact combined value.

### Example

```k4
state .
```

During ordinary interpretation this prints `0`.

`state` only pushes the status value; it does not print it or change the current state.

### See also

[`:`](https://github.com/boredowl-public/K4/wiki/Word---(colon)), [`;`](https://github.com/boredowl-public/K4/wiki/Word---;), [`and`](https://github.com/boredowl-public/K4/wiki/Word---and), [`Creating New Words`](https://github.com/boredowl-public/K4/wiki/Creating-New-Words)
