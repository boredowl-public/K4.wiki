# leave

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Exit the innermost active do loop.

## Stack effect

~~~text
( -- )
~~~

## Example

~~~forth
: first 10 0 do I . leave loop ; first
~~~
