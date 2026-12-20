# Compact K4 and packed memory

Design the application using typed payloads. In KAT, choose **Project Source → Generate → Optimise…** to compare Structured K4 and Compact K4 dictionary usage on each enabled node. Selecting a mode saves the project preference and opens a preview. Review it and choose **Build** to update the assembled sources.

Structured K4 uses [K4 structs](K4-Structs). Compact K4 can replace eligible outgoing telemetry structs with fixed buffers. The model still defines field order, width and signedness. J4 receives the same [packed wire format](Packed-Structures-and-K4–J4-Interoperability). Typed actuator receivers retain their structs. Keep Structured K4 if handwritten code relies on generated struct accessors.

## Declare the target's capabilities

The following lines are **J4 component model declarations**. Place them in the Model vocabulary after declaring the K4 host. Replace `probe` with your host constant.

```j4
[ probe nativeStore16 ].
[ probe nativeFetch16 ].
```

Declare only the words supported by the firmware running on that node. These declarations tell the generator what it may emit. They do not install firmware or detect the device's capabilities. A successful dictionary check uses the local firmware image, which can differ from the device.

| Host declaration | Compact K4 behaviour |
| --- | --- |
| Neither | Uses portable byte operations where a cell access would be unsuitable. |
| `nativeStore16` | Writes packed `i16` and `u16` fields with [`!16`](Word---!16). |
| `nativeFetch16` | Reads 16-bit sequence counters with [`@16`](Word---@16). It also reads the low two bytes of 24-bit counters and both pairs of unaligned 32-bit counters. |
| Both | Can use both words in a packed counter update. |

An aligned 32-bit sequence counter still uses `@` and `!`. A 24-bit counter uses a byte read for its high byte. The optimiser masks individual byte reads to prevent sign extension. On older targets, omit unsupported declarations, regenerate and rebuild before downloading.

## Worked example

Consider a frame with layout `status:u8,seq:u16`. The counter starts at byte offset 1. With both words available, the following standalone K4 example shows the generated update and verifies rollover. A cell reserves enough storage for the three payload bytes. Only those three bytes belong on the wire.

```forth
create ks0
0 ,
0xA5 ks0 !c
65535 ks0 1 + !16
: nextSeq ks0 1 + @16 1 + ks0 1 + !16 ;
nextSeq
ks0 1 + @16 0 = assert
ks0 @c 255 and 0xA5 = assert
nextSeq
ks0 1 + @16 1 = assert
```

## What saves dictionary space?

A narrower payload can require more K4 instructions to pack. In an AD44-Bench comparison, four `u16` analogue readings and four `bool` digital readings reduced the frame from 48 to 28 bytes. The portable packing code left 1,304 bytes free in the 12 KiB dictionary. Using `!16` for the four analogue fields left 1,448 bytes free, a saving of 144 bytes with the same 28-byte frame.

Both AD44-Bench and AD44-WaveBench use aligned 32-bit sequence counters, so `@16` made no further difference there. A separate mixed-width counter test saved 240 bytes when `@16` was enabled alongside `!16`. These are firmware-emulation results for those specific builds. Use the optimiser comparison for your own model and target.
