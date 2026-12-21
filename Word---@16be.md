# `@16be`

**Stack effect** `( address -- u16 )`

Fetch an unsigned 16-bit value in big-endian order. The result ranges from 0 to 65,535. The example reads 2 consecutive bytes at offset one. The first byte of the allocated cell is unused.

### Example

```forth
create buf16be
0 ,
0x81 buf16be 1 + !c
0x23 buf16be 2 + !c
buf16be 1 + @16be 0x8123 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
