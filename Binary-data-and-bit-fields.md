# Binary data and bit fields

Use these core K4 words to decode sensor buffers, store packed data and extract fields from a cell. Check that the target firmware contains the words you use.

## Reading and writing memory

An address points to the first byte. Odd addresses work. Supply enough readable or writable memory for the whole field. Multi-byte accesses use separate byte operations and have no atomicity guarantee.

The default byte order is **little-endian**. The suffix **be** means big-endian. The letter **s** selects a signed two’s complement result. For example, the bytes `FE FF` give 65,534 with `@16`, −2 with `@s16` and 65,279 with `@16be`.

| Word | Stack effect | Operation |
| --- | --- | --- |
| [`@u8`](Word---@u8) | `( address -- u8 )` | Fetch an unsigned 8-bit value |
| [`@s8`](Word---@s8) | `( address -- s8 )` | Fetch a signed 8-bit value |
| [`@16`](Word---@16) | `( address -- u16 )` | Fetch an unsigned 16-bit value in little-endian order |
| [`@s16`](Word---@s16) | `( address -- s16 )` | Fetch a signed 16-bit value in little-endian order |
| [`@16be`](Word---@16be) | `( address -- u16 )` | Fetch an unsigned 16-bit value in big-endian order |
| [`@s16be`](Word---@s16be) | `( address -- s16 )` | Fetch a signed 16-bit value in big-endian order |
| [`@24`](Word---@24) | `( address -- u24 )` | Fetch an unsigned 24-bit value in little-endian order |
| [`@24be`](Word---@24be) | `( address -- u24 )` | Fetch an unsigned 24-bit value in big-endian order |
| [`!16`](Word---!16) | `( value address -- )` | Store the low 16 bits in little-endian order |
| [`!16be`](Word---!16be) | `( value address -- )` | Store the low 16 bits in big-endian order |
| [`!24`](Word---!24) | `( value address -- )` | Store the low 24 bits in little-endian order |
| [`!24be`](Word---!24be) | `( value address -- )` | Store the low 24 bits in big-endian order |

## Working with a cell

Number bits from zero at the least significant end. A field must contain at least one bit and fit entirely in a cell. Invalid widths or positions raise `InvalidArg`. The swap words operate on one value. The ordinary `swap` word exchanges two stack items.

| Word | Stack effect | Operation |
| --- | --- | --- |
| [`signextend`](Word---signextend) | `( x width -- signed )` | Interpret the low width bits as a signed integer |
| [`bits`](Word---bits) | `( x position width -- unsigned )` | Extract an unsigned field |
| [`sbits`](Word---sbits) | `( x position width -- signed )` | Extract a signed field |
| [`swap16`](Word---swap16) | `( x -- y )` | Reverse the low two bytes |
| [`swap32`](Word---swap32) | `( x -- y )` | Reverse the low four bytes |

## Decode a BME280 raw measurement

The three bytes below contain a 20-bit measurement in bits 23 through 4. Fetch all three bytes in big-endian order and discard the low nibble.

```forth
create samplebuf
0 ,
0x65 samplebuf !c
0x5A samplebuf 1 + !c
0xC0 samplebuf 2 + !c
samplebuf @24be 4 20 bits 415148 = assert
```

[I²C register access](I2C-register-access) · [K4 word index](K4-Index-of-words)
