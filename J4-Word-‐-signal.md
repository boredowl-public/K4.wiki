# signal

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Send a signal through the current K4 connection.

## Stack effect

~~~text
( signum object -- )
~~~

## Example

~~~forth
0x204 true signal
~~~

## Packed struct payloads

A struct supplies its packed bytes through the normal object payload interface:

~~~forth
." temp:i16,gain:f32" struct Reading
Reading sample
-30 sample.temp!
1.5 sample.gain!
0x210 sample signal
~~~

This sends six payload bytes. Local parameters, private fields and methods are excluded. The receiver must already know the layout, or arrange a separate metadata exchange. See [J4 structs](J4-Structs) for automatic reception and [interoperability](Packed-Structures-and-K4–J4-Interoperability) for K4 examples.
