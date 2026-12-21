# `iic2!8`

**Stack effect** `( addr reg value -- success )`

Write a 8-bit register on pocketEDDIE controller 2. Send the low byte of reg followed by the low 8 bits of value. The returned flag has the same meaning as the controller’s raw write flag.

This example targets a simulated device at unshifted address `0x52`. It sends `10 81` and checks the write flag. Use a suitable writable register before trying it on hardware.

### Example

```forth
0x52 0x10 0x81 iic2!8 assert
```

[I²C register access](I2C-register-access) · [K4 word index](K4-Index-of-words)
