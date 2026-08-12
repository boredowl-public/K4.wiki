# sreplace

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Replace text and limit the result to a maximum length.

## Stack effect

~~~text
( search replacement source maximum -- result )
~~~

## Example

~~~forth
." cat" ." owl" ." cat sat" 40 sreplace .
~~~
