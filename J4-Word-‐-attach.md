# attach

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Associate an incoming signal number with a handler word.

## Stack effect

~~~text
( signum -- deferred word )
~~~

## Example

~~~forth
: rpm 0 payload.int32 . ; 0x200 attach rpm
~~~
