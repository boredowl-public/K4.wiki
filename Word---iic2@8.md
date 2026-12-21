# `iic2@8`

**Stack effect** `( addr reg -- u8 )`

Read an unsigned 8-bit register on pocketEDDIE controller 2. Send the low byte of reg and read one byte. The result is a scalar. A failed transfer raises a board error.

The simulated device at unshifted address `0x52` returns `81` from register `0x10`.

### Example

```forth
0x52 0x10 iic2@8 0x81 = assert
```

[I²C register access](I2C-register-access) · [K4 word index](K4-Index-of-words)
