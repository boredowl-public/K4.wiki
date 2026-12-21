# !16

For big-endian output use [`!16be`](Word---!16be). See [Binary data and bit fields](Binary-data-and-bit-fields) for other widths.

**Stack effect** `( value address -- )`

This core K4 word consumes a value and a destination address. It writes the low 16 bits of the value in little-endian order. The least significant byte goes at `address`, the next at `address + 1`. Higher bits are discarded without a range check.

## Store a field between two other bytes

This example reserves a cell, sets two guard bytes and writes a 16-bit field at offset 1. The checks use `255 and` because `@c` can sign-extend a byte.

```forth
create packet
0 ,
0xAA packet !c
0x55 packet 3 + !c
0x123456 packet 1 + !16
packet @c 255 and 0xAA = assert
packet 1 + @c 255 and 0x56 = assert
packet 2 + @c 255 and 0x34 = assert
packet 3 + @c 255 and 0x55 = assert
```

The four bytes are now `AA 56 34 55`. With [`@16`](Word---@16) available, continue in the same session to check truncation and the signed bit pattern.

```forth
packet 1 + @16 0x3456 = assert
-2 packet 1 + !16
packet 1 + @16 65534 = assert
```

Both bytes must be writable. Odd addresses are supported. The write has no atomicity guarantee. Avoid using it for registers requiring a single bus transaction.

## Firmware and KAT

The Compact K4 optimiser can emit `!16` for packed `i16` and `u16` fields when the host declares `nativeStore16`. A sensor reading can be written this way without fetching its previous value.

See [`!c`](Word---!c), [`!`](Word---!), [Compact K4 and packed memory](Compact-K4-and-packed-memory) and the [K4 word index](K4-Index-of-words).
