# `!16be`

**Stack effect** `( value address -- )`

Store the low 16 bits in big-endian order. Higher bits are discarded. The example writes the bytes `34 56` beginning at offset one.

### Example

```forth
create out16be
0 ,
0x7F123456 out16be 1 + !16be
out16be 1 + @u8 0x34 = assert
out16be 2 + @u8 0x56 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
