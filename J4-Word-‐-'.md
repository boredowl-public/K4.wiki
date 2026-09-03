# '

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Push a reference to the following word without executing it. The reference can be passed to words such as `apply`.

## Stack effect

~~~text
( "word" -- word-reference )
~~~

## Example

~~~forth
: show . ;
' show values apply
~~~
