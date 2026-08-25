# @

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Fetch and push a variable's stored value. `@` is an alias for [`fetch`](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-fetch).

An error is reported if the variable has not yet been assigned.

## Stack effect

~~~text
( variable -- value )
~~~

## Example

~~~forth
variable count 10 count ! count @ .
~~~
