# `bits`

**Stack effect** `( x position width -- unsigned )`

Extract an unsigned field. Position counts from bit zero at the right. The selected field moves down to bit zero. Here bits 4 through 7 contain hexadecimal B.

### Example

```forth
0xABC 4 4 bits 11 = assert
0x80 7 1 bits 1 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
