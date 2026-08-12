# does>

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Begin the runtime behaviour of words produced by create. When a created word executes, J4 first pushes that word's reference and then executes the code following does>. does> must follow create in the same compiled definition.

## Stack effect
( -- created-word ) before the does> body executes

## Example
    : value-maker create store does> fetch ;
    42 value-maker answer
    answer .

The example prints 42.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)