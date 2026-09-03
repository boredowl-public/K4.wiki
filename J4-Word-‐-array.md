# array

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Define a named, fixed-size, multidimensional array. All cells start unassigned. Executing the new name pushes the array object directly.

## Stack effect

~~~text
( d1 ... dn n "name" -- )
~~~

`n` is the number of dimensions. The preceding `n` values give their sizes. Array indices are zero-based.

## Example

~~~forth
3 4 2 array grid
0 0 42 grid !
0 0 grid @ .
~~~

This defines `grid` as a 3 × 4 array and prints `42`.
