# `signextend`

**Stack effect** `( x width -- signed )`

Interpret the low width bits as a signed integer. Higher bits are ignored. Width must be between one and the cell size in bits. This example decodes a negative 12-bit calibration coefficient.

### Example

```forth
0xF80 12 signextend -128 = assert
0x07F 12 signextend 127 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
