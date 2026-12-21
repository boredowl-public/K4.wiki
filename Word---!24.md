# `!24`

**Stack effect** `( value address -- )`

Store the low 24 bits in little-endian order. Higher bits are discarded. The example writes the bytes `56 34 12` beginning at offset one.

### Example

```forth
create out24
0 ,
0x7F123456 out24 1 + !24
out24 1 + @u8 0x56 = assert
out24 2 + @u8 0x34 = assert
out24 3 + @u8 0x12 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
