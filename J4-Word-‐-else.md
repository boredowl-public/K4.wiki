# else

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Introduce the alternative clause of an if structure.

## Stack effect

~~~text
( -- )
~~~

## Example

~~~forth
: choose if ." yes" . else ." no" . then ; false choose
~~~
