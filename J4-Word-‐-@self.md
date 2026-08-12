# @self

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Push a copy of the J4Object stored inside the enclosing compiled word. @self is compile-only: while compiling, it emits an instruction bound to that definition. Execution fails if the word's self object has not yet been assigned.

## Stack effect
( -- object )

## Example
    : remember !self @self ;
    22 remember .

The example stores 22 in remember, then @self pushes the same value and . prints it.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)