# createRecord

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Create a mutable Record with keys declared by a comma-separated string.

## Stack effect

~~~text
( keys -- record )
~~~

## Example

~~~forth
." rpm,running,note" createRecord constant sample
~~~
