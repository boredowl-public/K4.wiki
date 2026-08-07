# flags

Modify the flags byte of a K4 dictionary word. The low byte of the control value is the flag mask; bits 8 and 9 select the operation.

### Stack Notation

`( word-address control -- word-address )`

The word address remains on the stack so that changes can be chained or inspected with `?flags`.

| Control range | Operation |
| --- | --- |
| `0x000 + mask` | Replace the complete flags byte with `mask`. |
| `0x100 + mask` | Set the selected bits. |
| `0x200 + mask` | Clear the selected bits. |
| `0x300 + mask` | Toggle the selected bits. |

The control value must be between `0x000` and `0x3ff`. Values outside that range produce an invalid flag-value error.

### Example

```k4
: sample ;
addr sample
0x140 flags       (* set the persistent bit, 0x40 *)
?flags .x         (* prints 0x40; address remains *)
0x240 flags       (* clear the persistent bit *)
drop
```

The currently defined flag bits are `0x01` for string treatment, `0x02` for direct variable access, `0x40` for persistence, and `0x80` for a vocabulary root. Changing flags changes how K4 interprets the word, so only set combinations appropriate to that word's type.

### See also

[`?flags`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)flags), [`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`Persistent Variables`](https://github.com/boredowl-public/K4/wiki/Persistent-Variables)
