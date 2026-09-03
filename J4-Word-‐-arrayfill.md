# arrayfill

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Fill every cell of a static array with an independent copy of an object. It is refused for dynamic arrays, whose extent is created with `append`.

## Stack effect

~~~text
( object array -- )
~~~

## Example

~~~forth
3 1 array values
0 values arrayfill
~~~
