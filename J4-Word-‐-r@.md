# r@

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Copy the top return-stack object to the data stack without removing it from the return stack.

## Stack effect

~~~text
( -- a ; R: a -- a )
~~~

## Example

~~~forth
42 >r r@ . r< drop
~~~
