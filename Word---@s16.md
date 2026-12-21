# `@s16`

**Stack effect** `( address -- s16 )`

Fetch a signed 16-bit value in little-endian order. The result ranges from -32,768 to 32,767. The example reads 2 consecutive bytes at offset one. The first byte of the allocated cell is unused.

### Example

```forth
create bufs16
0 ,
0x23 bufs16 1 + !c
0x81 bufs16 2 + !c
bufs16 1 + @s16 -32477 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
