# begin

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Begin an indefinite loop structure.

## Stack effect

~~~text
( -- )
~~~

## Example

~~~forth
: countdown begin 1 - dup ifz leave then repeat ;
~~~
