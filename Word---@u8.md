# `@u8`

**Stack effect** `( address -- u8 )`

Fetch an unsigned 8-bit value. The result ranges from 0 to 255. The example reads one byte at offset one. The first byte of the allocated cell is unused.

### Example

```forth
create bufu8
0 ,
0x81 bufu8 1 + !c
bufu8 1 + @u8 129 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
