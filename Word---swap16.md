# `swap16`

**Stack effect** `( x -- y )`

Reverse the low two bytes. Higher bytes are discarded. This operation leaves one value on the stack.

### Example

```forth
0x123456 swap16 0x5634 = assert
```

[Binary data and bit fields](Binary-data-and-bit-fields) · [K4 word index](K4-Index-of-words)
