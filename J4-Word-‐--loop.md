# +loop

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Complete a do loop using an increment from the stack.

## Stack effect

~~~text
( increment -- )
~~~

## Example

~~~forth
: evens 10 0 do I . 2 +loop ; evens
~~~
