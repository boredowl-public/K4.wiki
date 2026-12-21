# `!24be`

**Stack effect** `( value address -- )`

Store the low 24 bits in big-endian order. Higher bits are discarded. The example writes the bytes `12 34 56` beginning at offset one.

### Example

```forth
create out24be
0 ,
0x7F123456 out24be 1 + !24be
out24be 1 + @u8 0x12 = assert
out24be 2 + @u8 0x34 = assert
out24be 3 + @u8 0x56 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
