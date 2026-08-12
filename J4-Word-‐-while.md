# while

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Continue a begin block while its Boolean condition is true.

## Stack effect

~~~text
( condition -- )
~~~

## Example

~~~forth
: down begin dup while dup . 1 - repeat ;
~~~
