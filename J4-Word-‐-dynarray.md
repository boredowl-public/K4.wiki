# dynarray

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Define a named array whose highest dimension starts at size zero and grows with `append`. Any lower dimensions have fixed sizes.

## Stack effect

~~~text
( d1 ... dn-1 n "name" -- )
~~~

A one-dimensional dynamic array needs no dimension-size value before `n`. Executing the new name pushes the array object directly.

## Example

~~~forth
1 dynarray log
4 2 dynarray rows
~~~

`log` is a one-dimensional dynamic array. `rows` has four fixed columns and a growing row dimension.
