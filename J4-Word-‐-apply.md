# apply

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Visit every assigned array element in declared dimension order, push it, and invoke the supplied word. `apply` does not collect or reshape results; the invoked word controls its own stack behavior. Applying a word to an empty dynamic array does nothing.

While the word runs, the current array and position are available on the return stack so that `arrayput` can replace the current element. The invoked word must keep its own return-stack use balanced.

## Stack effect

~~~text
( word-reference array -- )
~~~

## Example

~~~forth
: show . ;
' show values apply
~~~
