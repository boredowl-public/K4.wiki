# do

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Begin a counted loop using a limit and initial index.

## Stack effect

~~~text
( limit index -- )
~~~

## Example

~~~forth
: numbers 5 0 do I . loop ; numbers
~~~
