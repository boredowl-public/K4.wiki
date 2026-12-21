# `iic2!16`

**Stack effect** `( addr reg value -- success )`

Write a 16-bit register on pocketEDDIE controller 2. Send the low byte of reg followed by the low 16 bits of value in little-endian order. The returned flag has the same meaning as the controller’s raw write flag.

This example targets a simulated device at unshifted address `0x52`. It sends `10 81 23` and checks the write flag. Use a suitable writable register before trying it on hardware.

### Example

```forth
0x52 0x10 0x2381 iic2!16 assert
```

[I²C register access](I2C-register-access) · [K4 word index](K4-Index-of-words)
