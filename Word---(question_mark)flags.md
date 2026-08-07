# ?flags

Read the flags byte of a K4 dictionary word. The word address remains on the stack and the current flags value is pushed above it, allowing the address to be reused by `flags` or another dictionary operation.

### Stack Notation

`( word-address -- word-address flag-byte )`

Use `addr` to place a word's dictionary address on the stack:

```k4
variable counter
addr counter ?flags .x
drop
```

`.x` prints the flags value in hexadecimal and consumes it. The final `drop` removes the word address retained by `?flags`.

The currently defined flag bits are:

| Bit | Meaning |
| --- | --- |
| `0x01` | Treat the word as a string. |
| `0x02` | Direct variable access. |
| `0x40` | Persistent word. |
| `0x80` | Vocabulary root. |

### See also

[`flags`](https://github.com/boredowl-public/K4/wiki/Word---flags), [`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr)
