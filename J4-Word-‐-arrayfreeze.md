# arrayfreeze

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Convert a dynamic array into a fixed-size static array in place, at its current length. The same object is returned and existing values and references are preserved.

After freezing, `append` is no longer allowed, while indexed storage with `!` or `store` becomes available.

## Stack effect

~~~text
( dynamic-array -- static-array )
~~~

## Example

~~~forth
1 dynarray log
1.0 log append
2.0 log append
3.0 log append
log arrayfreeze
~~~
