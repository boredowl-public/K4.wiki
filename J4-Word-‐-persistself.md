# persistself

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Restore the enclosing compiled word's self object from J4 persistent storage and register that word for later saving by persists. persistself is compile-only and uses the compiled word's name as its persistence key. Supported persistent values are numbers, Booleans, Strings, and an empty value.

## Stack effect
( -- )

## Example
    : saved-value persistself !self @self ;
    42 saved-value .
    persists

The example restores and registers saved-value when it is compiled, stores and prints 42 when it executes, and then writes the value to persistent storage.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)