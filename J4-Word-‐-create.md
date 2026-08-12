# create

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Mark the point in a defining word where execution creates and names a new word. The next input token becomes the created word's name. Code between create and does> initializes the new word; the created word reference is available on the stack. create is only valid while compiling a definition.

## Stack effect
( -- created-word ) during initialization

## Example
    : cell create store ;
    7 cell seven
    seven fetch .

The example prints 7.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)