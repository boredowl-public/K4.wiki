# @

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Fetch and push a variable's stored value or an array element. `@` is an alias for [`fetch`](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-fetch).

Array indices are zero-based and one index is required for each dimension. An error is reported if the variable or selected array cell has not yet been assigned.

## Stack effect

~~~text
( variable -- value )
( index1 ... indexn array -- value )
~~~

## Example

~~~forth
variable count 10 count ! count @ .
3 1 array values 42 0 values ! 0 values @ .
~~~
