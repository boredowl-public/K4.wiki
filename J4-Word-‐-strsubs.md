# strsubs

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Extract a substring using one-based positions.

## Stack effect

~~~text
( start end string -- substring )
~~~

## Example

~~~forth
2 4 ." abcdef" strsubs .
~~~
