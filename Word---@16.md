# @16

**Stack effect** `( address -- u16 )`

This core K4 word reads two consecutive bytes in little-endian order. The byte at `address` supplies bits 0–7 and the next byte supplies bits 8–15. The result is an unsigned value from 0 to 65,535, even when the high bit is set.

## Read a field at an odd offset

The first byte of this buffer is reserved for a tag. Write the two data bytes separately and check the result.

```forth
create packet
0 ,
0x34 packet 1 + !c
0x12 packet 2 + !c
packet 1 + @16 0x1234 = assert
```

For signed little-endian data use [`@s16`](Word---@s16) on current firmware. Use [`@16be`](Word---@16be) or [`@s16be`](Word---@s16be) when the high byte comes first.

A signed field uses the same bytes. For example, `FE FF` represents −2 as an `i16`, but `@16` returns 65,534. To interpret the result as a signed 16-bit integer on a 32-bit K4 target, subtract 65,536 when bit 15 is set.

```forth
: readSigned16 @16 dup 32767 > if 65536 - then ;
create reading
0 ,
-2 reading !16
reading @16 65534 = assert
reading readSigned16 -2 = assert
```

Both bytes must be readable. Odd addresses are supported. The read has no atomicity guarantee. Use the hardware-specific access method for a register requiring a single bus transaction.

## Firmware and KAT

Check that the target firmware includes `@16`. Firmware providing `!16` alone cannot execute this word. The Compact K4 optimiser can use it to read packed sequence counters when the host declares `nativeFetch16`.

See [`!16`](Word---!16), [`@c`](Word---@c), [`@`](Word---@), [Compact K4 and packed memory](Compact-K4-and-packed-memory) and the [K4 word index](K4-Index-of-words).
