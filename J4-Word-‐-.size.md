# .size

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Push the current size of one array dimension. Dimensions are numbered from zero.

This private method works for static and dynamic arrays. For the growing dimension of a dynamic array, it reports the current appended length.

## Stack effect

~~~text
( dimension array.size -- size )
~~~

## Example

~~~forth
3 4 2 array grid
0 grid.size .
1 grid.size .
~~~

This prints `3` and `4`.
