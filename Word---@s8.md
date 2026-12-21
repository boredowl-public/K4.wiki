# `@s8`

**Stack effect** `( address -- s8 )`

Fetch a signed 8-bit value. The result ranges from -128 to 127. The example reads one byte at offset one. The first byte of the allocated cell is unused.

### Example

```forth
create bufs8
0 ,
0x81 bufs8 1 + !c
bufs8 1 + @s8 -127 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
