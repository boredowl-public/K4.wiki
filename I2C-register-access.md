# I²C register access

Use these board words for devices with a **one-byte register or command** followed by one or two data bytes. Supply the unshifted device address. Only the low eight bits of the register are sent. The rightmost input is on top of the stack.

A read sends the register and reads the response in a combined transaction. The result is an unsigned integer. A transfer error propagates from the board driver. A write returns the underlying `iicw` success flag. Check it with `assert` or handle a false result. On multiEDDIE the flag indicates transfer acceptance.

**Byte order applies to the data only.** For a register numbered `0x10` and a value of `0x1234`, `iic!16` sends `10 34 12` and `iic!16be` sends `10 12 34`. The address phase is omitted here.

## Register words

Select a word for an example. Controller 1 uses the `iic` prefix. On pocketEDDIE the second controller uses `iic2`. Check firmware support before loading a driver.

| Controller 1 | pocketEDDIE controller 2 | Stack effect | Data |
| --- | --- | --- | --- |
| [`iic@8`](Word---iic@8) | [`iic2@8`](Word---iic2@8) | `( addr reg -- u8 )` | One byte |
| [`iic@16`](Word---iic@16) | [`iic2@16`](Word---iic2@16) | `( addr reg -- u16 )` | Little-endian |
| [`iic@16be`](Word---iic@16be) | [`iic2@16be`](Word---iic2@16be) | `( addr reg -- u16 )` | Big-endian |
| [`iic!8`](Word---iic!8) | [`iic2!8`](Word---iic2!8) | `( addr reg value -- success )` | One byte |
| [`iic!16`](Word---iic!16) | [`iic2!16`](Word---iic2!16) | `( addr reg value -- success )` | Little-endian |
| [`iic!16be`](Word---iic!16be) | [`iic2!16be`](Word---iic2!16be) | `( addr reg value -- success )` | Big-endian |

## Read an ADS1115 conversion

With the ADC configured and a conversion ready, register zero holds the signed result in big-endian order. At the ±4.096 V PGA setting, scale the code to integer millivolts. This definition reads the existing result without starting a conversion.

```forth
: adc-mv 0x48 0 iic@16be 16 signextend 4096 32768 */ ;
```

## Read a BME280 coefficient

For a BME280 at address `0x76`, the temperature calibration coefficient T2 occupies registers `0x8A` and `0x8B`, low byte first.

```forth
: read-t2 0x76 0x8A iic@16 16 signextend ;
```

## Use a controller object

Load the KAT fragment `I2C1` followed by `I2C1Regs`. For pocketEDDIE controller 2 use `I2C2` followed by `I2C2Regs`. The optional methods take the same arguments and return the same results as their native counterparts. Replace the word with the corresponding method on the bus instance.

| Method | Stack effect | Data |
| --- | --- | --- |
| `.read8` | `( addr reg -- u8 )` | One byte |
| `.read16` | `( addr reg -- u16 )` | Little-endian |
| `.read16be` | `( addr reg -- u16 )` | Big-endian |
| `.write8` | `( addr reg value -- success )` | One byte |
| `.write16` | `( addr reg value -- success )` | Little-endian |
| `.write16be` | `( addr reg value -- success )` | Big-endian |

The simulated device used in the word examples returns bytes `81 23`.

```forth
i2c1 bus1
0x52 0x10 bus1.read16 0x2381 = assert
0x52 0x10 bus1.read16be 0x8123 = assert
```

## Longer transactions

Use `iicw`, `iicr` and `iicwr` for other packet layouts and burst transfers. On boards using a shared read buffer, consume or copy its contents before another read, including a scalar register read. Serialize access to each controller.

[Binary data and bit fields](Binary-data-and-bit-fields) · [UniProbe](Uniprobe-System-Words) · [μEDDIE](muEDDIE-System-Words) · [K4 word index](K4-Index-of-words)
