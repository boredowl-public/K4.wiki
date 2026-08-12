# databaseexception

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

A global J4 variable containing the error message from the last failed database operation. Successful database operations clear it to a blank String.

## Stack effect
( -- variable )

## Example
    databaseexception fetch .

Use fetch because databaseexception is a variable reference.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)