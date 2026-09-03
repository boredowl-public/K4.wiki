# store

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Store a value in a variable or at an indexed position in a static array.

Array indices are zero-based and one index is required for each dimension. Direct indexed storage is refused for dynamic arrays; use `append`, or use `arrayfreeze` before indexed storage.

## Stack effect

~~~text
( value variable -- )
( value index1 ... indexn array -- )
~~~

## Example

~~~forth
variable count 10 count store
3 1 array values 42 0 values store
~~~
