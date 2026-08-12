# J

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Push the next outer loop index.

## Stack effect

~~~text
( -- index )
~~~

## Example

~~~forth
: grid 2 0 do 2 0 do J . I . loop loop ; grid
~~~
