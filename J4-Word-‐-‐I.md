# -I

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Push the remaining range of the innermost loop.

## Stack effect

~~~text
( -- remaining )
~~~

## Example

~~~forth
: remain 3 0 do -I . loop ; remain
~~~
