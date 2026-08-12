# !self

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Store a copy of the top J4Object in storage uniquely owned by the enclosing compiled word. !self is compile-only: while compiling, it emits an instruction bound to that definition; when the definition executes, the instruction consumes and stores the top object.

## Stack effect
( object -- )

## Example
    : remember !self @self ;
    11 remember .

The example stores 11 inside remember, fetches it again, and prints 11. Each compiled word has independent self storage.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)