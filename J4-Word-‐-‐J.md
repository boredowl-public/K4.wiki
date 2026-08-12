# -J

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Push the remaining range of the next outer loop.

## Stack effect

~~~text
( -- remaining )
~~~

## Example

~~~forth
: remain2 2 0 do 1 0 do -J . loop loop ; remain2
~~~
