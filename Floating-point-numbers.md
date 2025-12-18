# Floating point

All quantities in K4 depend on the natural size of a machine word. On your desktop that will nearly always mean 64 bits these days. On most embedded microcontrollers this is 32 bits. For now K4 is only being ported to 32 bit ARM and ESP machines. Without any additional support, K4 treats these quantities as signed integers.

We do have the option though of treating those quantities as floating point numbers. On 64 bit machines these will typically be "double-precision" and on 32 bit machines "single-precision". The exact implementation and range of these two types depends on the compiler used to build K4. For the sake of this exposition we can fairly safely assume that it is GCC or LLVM/Clang which generally use IEEE754 Floating Point numbers [ Wikipedia ](https://en.wikipedia.org/wiki/IEEE_754). The applicable details are:

| IEEE Name | Type | Format | Range |
|-----------|------|--------|-------|
| binary32  | Single precision binary | 24 bit mantissa, 7 bit exponent base 2 signed | 3.40×10^38 .. 1.18×10^−38 |
| binary64  | Double precision binary | 53 bit mantissa, 10 bit exponent base 2 signed | 1.80×10^308 .. 2.23×10^−308 |

## In K4

There are words specifically designed to treat the values on the stack as floating point numbers. Additionally, there are words that parse strings in floating point format as well as print floating point numbers to the console and strings. Lastly there are conversions to and from integers.

Operations on the stack must be of the same type. It will not give a sensible result to add an integer to a float. The original operations like +, -, * and / assume the values on the stack have integer format. New operators like f+, f-, f* and f/ treat the binary values as being in floating point format.

The tokeniser also becomes aware of floating point numbers when support is compiled in. A number without a decimal is an integer and a number with a decimal is a float. A float with an integral value (eg. 2) has to be entered as 2.0 to have it put on the stack in floating point format. The tokeniser also understands floating point exponents (with and without signs) like 1.7e+2 or 3.4e-7 or 5.1e8.    

To check if your installation of K4 has floats try `floats?` and k4 will tell you.
    



