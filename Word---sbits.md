# `sbits`

**Stack effect** `( x position width -- signed )`

Extract a signed field. Position counts from bit zero at the right. The highest selected bit is the sign. The four-bit value B represents −5.

### Example

```forth
0xABC 4 4 sbits -5 = assert
0xABC 4 4 bits 4 signextend -5 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
