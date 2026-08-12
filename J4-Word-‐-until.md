# until

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Repeat a begin block until its Boolean condition is true.

## Stack effect

~~~text
( condition -- )
~~~

## Example

~~~forth
: waitzero begin 1 - dup 0 = until ;
~~~
