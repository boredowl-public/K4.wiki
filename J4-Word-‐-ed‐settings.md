# ed-settings

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Retain the system ID and integer run number used by subsequent ed-insert operations. The settings remain active for repeated inserts until ed-settings is called again or the interpreter is recreated.

## Stack effect
( systemid run -- )

## Example
    ." system-a" 1 ed-settings

The matching Experiment row must exist before data is inserted.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)