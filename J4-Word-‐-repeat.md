# repeat

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Complete a begin/while loop.

## Stack effect

~~~text
( -- )
~~~

## Example

~~~forth
: down begin dup while dup . 1 - repeat ;
~~~
