# ifnz

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Execute the following clause when the numeric value is non-zero.

## Stack effect

~~~text
( value -- )
~~~

## Example

~~~forth
: nonzero? ifnz ." nonzero" . then ; 4 nonzero?
~~~
