# `swap32`

**Stack effect** `( x -- y )`

Reverse the low four bytes. Higher bytes on wider hosts are discarded. A result with bit 31 set can display as negative on a 32-bit target.

### Example

```forth
0x12345678 swap32 0x78563412 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
