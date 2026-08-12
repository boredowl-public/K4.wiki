# I

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Push the current innermost loop index.

## Stack effect

~~~text
( -- index )
~~~

## Example

~~~forth
: numbers 3 0 do I . loop ; numbers
~~~
