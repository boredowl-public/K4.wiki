# detach

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Remove a signal-handler association.

## Stack effect

~~~text
( signum -- deferred word )
~~~

## Example

~~~forth
0x200 detach rpm
~~~
