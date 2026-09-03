# arrayclear

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Clear an array while retaining the same array object.

For a dynamic array, it removes every appended slice and resets the growing dimension to zero. For a static array, it unassigns every cell while retaining the declared shape.

## Stack effect

~~~text
( array -- )
~~~

## Example

~~~forth
log arrayclear
~~~
