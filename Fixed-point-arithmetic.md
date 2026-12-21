# Fixed-point arithmetic in K4

These six core flashwords support scaling and compensation with signed integers. They require firmware containing the new words. On a 32-bit UniProbe, multiplication uses a 64-bit intermediate. Only the final result narrows to one cell. An out-of-range result retains its low bits, so choose a scale that keeps the result representable.

| Word | Stack effect | Operation |
| --- | --- | --- |
| [`*/`](https://github.com/boredowl-public/K4/wiki/Word---(star)(slash)) | `( a b d -- q )` | Divide a full-width product by a signed divisor |
| [`*>>`](https://github.com/boredowl-public/K4/wiki/Word---(star)(greater)(greater)) | `( a b n -- y )` | Multiply and shift right by n bits |
| [`*>>r`](https://github.com/boredowl-public/K4/wiki/Word---(star)(greater)(greater)r) | `( a b n -- y )` | Multiply and shift with rounding to nearest |
| [`sqr`](https://github.com/boredowl-public/K4/wiki/Word---sqr) | `( x -- y )` | Square a signed cell |
| [`sqr>>`](https://github.com/boredowl-public/K4/wiki/Word---sqr(greater)(greater)) | `( x n -- y )` | Square and shift the full product right |
| [`clamp`](https://github.com/boredowl-public/K4/wiki/Word---clamp) | `( x lo hi -- y )` | Limit a signed value to an inclusive interval |

## Choosing the rounding rule

For −3 divided by 2, `-3 1 2 */` gives −1 by truncation, `-3 1 1 *>>` gives −2 by arithmetic shift and `-3 1 1 *>>r` gives −1 because ties round upward. Preserve each rounding step when translating calibration equations.

## BME280 example

The pressure calculation needs both of these forms. The first doubles the quotient after division. Moving that factor into the numerator can change the last pascal.

```forth
700001 3125 40000 */ 2 * 109374 = assert
700001 6250 40000 */ 109375 = assert
```

On AD44-TMP37 the revised BME280 driver reduced dictionary use from 12,060 to 11,696 bytes, freeing 364 bytes. The comparison used the same 12 KiB UniProbe firmware image for both builds. Temperature, pressure and humidity matched across 134 distinct emulated test cases. Physical sensor testing remains outstanding.
