# `@24be`

**Stack effect** `( address -- u24 )`

Fetch an unsigned 24-bit value in big-endian order. The result ranges from 0 to 16,777,215. The example reads 3 consecutive bytes at offset one. The first byte of the allocated cell is unused.

### Example

```forth
create buf24be
0 ,
0x81 buf24be 1 + !c
0x23 buf24be 2 + !c
0x45 buf24be 3 + !c
buf24be 1 + @24be 0x812345 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
