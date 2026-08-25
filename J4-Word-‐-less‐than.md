# <

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Compare two numbers and push Boolean `true` when the preceding number is less than the top number. Both operands must be numbers.

## Stack effect

~~~text
( a b -- a<b? )
~~~

## Example

~~~forth
4 9 < .?
~~~

This prints `true`.
