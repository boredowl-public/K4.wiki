# .

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Remove and print the top object. Records are printed as CSV. Arrays are printed in nested bracket notation that reflects their shape; unassigned static-array cells appear as `_`, and dynamic arrays show only appended slices.

## Stack effect

~~~text
( object -- )
~~~

## Example

~~~forth
42 .
3 1 array values 0 values arrayfill values .
~~~
