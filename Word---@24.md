# `@24`

**Stack effect** `( address -- u24 )`

Fetch an unsigned 24-bit value in little-endian order. The result ranges from 0 to 16,777,215. The example reads 3 consecutive bytes at offset one. The first byte of the allocated cell is unused.

### Example

```forth
create buf24
0 ,
0x81 buf24 1 + !c
0x23 buf24 2 + !c
0x45 buf24 3 + !c
buf24 1 + @24 0x452381 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
