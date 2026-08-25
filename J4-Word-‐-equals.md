# =

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Compare two numbers and push Boolean `true` when they are equal. Both operands must be numbers; this word does not compare other J4 object types.

## Stack effect

~~~text
( a b -- a==b? )
~~~

## Example

~~~forth
5 5 = .?
~~~

This prints `true`.
