# experiment

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Insert an Experiment row. The pair of system ID and run number is unique; the same run number may be used by different systems. The word returns true on success and false on failure.

## Stack effect
( systemid run description -- success )

## Example
    ." system-a" 1 ." Initial experiment" experiment

On failure, databaseexception contains the error message.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)