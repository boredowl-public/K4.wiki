# arrayput

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Replace the current array element from inside a word invoked by `apply`. It works only with static arrays; freeze a dynamic array first to map it in place.

## Stack effect

~~~text
( value -- )
~~~

## Example

~~~forth
3 1 array values
1.0 0 values !
2.0 1 values !
3.0 2 values !

: double 2.0 * arrayput ;
' double values apply
~~~

`values` now contains `2.0`, `4.0`, and `6.0`.
