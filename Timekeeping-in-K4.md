# K4 Timekeeping

_Only some implementations of K4 include time keeping functions (these words are optionally compiled in). Use `time?` to query if time keeping is available._

## Epoch time

`now` stores the current Unix epoch time in the 64-bit register `r0`. Use `false now` for seconds or `true now` for milliseconds.

## Timekeeping functions

### `ld-r0-64` — read the full 64-bit register

Copies all 64 bits of `r0` onto the data stack without changing `r0` or scaling its value.

| Implementation | Stack effect |
| --- | --- |
| 32-bit K4, including muEDDIE | `( -- high low )` |
| 64-bit K4 | `( -- value )` |

On a 32-bit implementation, `high` contains bits 63–32 and `low` contains bits 31–0. The low word is on top of the stack. Each cell preserves its raw bit pattern, so a cell with its sign bit set may display as a negative integer.

Read the full millisecond timestamp on muEDDIE:

```forth
true now ld-r0-64
```

The stack now contains the high word followed by the low word. This avoids the single-cell range limit of `1 ld-r0` for epoch milliseconds. The existing `ld-r0` takes a divisor and returns a scaled result in one native cell; `ld-r0-64` takes no divisor and preserves the complete value.

`st-r0` accepts the same native-cell representation, so this round trip leaves `r0` unchanged and restores the original stack depth:

```forth
true now ld-r0-64 st-r0
```

`ld-r0-64` performs no unit conversion: after `false now`, the returned value represents seconds; after `true now`, it represents milliseconds. Firmware must include the new word before these examples can be used.

## Time-zones
