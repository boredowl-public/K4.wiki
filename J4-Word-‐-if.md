# if

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Execute the following clause when the Boolean condition is true.

## Stack effect

~~~text
( condition -- )
~~~

## Example

~~~forth
: show if ." yes" . then ; true show
~~~
