# assert

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Consume a Boolean condition. If it is true, continue execution with no other effect. If it is false, terminate the current execution with an `Assertion failed` error.

## Stack effect

~~~text
( condition -- )
~~~

## Example

~~~forth
: positive 0 > assert ." value is positive" . ;
5 positive
~~~

The message is printed because the comparison is true. Passing zero or a negative value terminates execution at `assert`, so the message is not printed.

## See also

[`if`](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-if)
