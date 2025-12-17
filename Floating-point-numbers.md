# Floating point

All quantities in K4 depend on the natural size of a machine word. On your desktop that will nearly always mean 64 bits these days. On most embedded microcontrollers this is 32 bits. For now K4 is only being ported to 32 bit ARM and ESP machines. Without any additional support, K4 treats these quantities as signed integers.

We do have the option though of treating those quantities as floating point numbers. On 64 bit machines these will typically be "double-precision" and on 32 bit machines "single-precision". The exact implementation and range of these two types depends on the compiler used to build K4. For the sake of this exposition we can fairly safely assume that it is GCC or LLVM/Clang which generally use IEEE754 Floating Point numbers [ Wikipedia ](https://en.wikipedia.org/wiki/IEEE_754). The applicable details are:

| IEEE Name | Type | Format | Range |
|-----------|------|--------|-------|
| binary32  | Single precision binary | 24 bit mantissa, 7 bit exponent base 2 signed | 3.40×10^38 .. 1.18×10^−38 |
| binary64  | Double precision binary | 53 bit mantissa, 10 bit exponent base 2 signed | 1.80×10^308 .. 2.23×10^−308 |




