# env-settings

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Retain the system ID used by subsequent env-record operations. The setting remains active for repeated inserts until env-settings is called again or the interpreter is recreated.

## Stack effect
( systemid -- )

## Example
    ." system-a" env-settings

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)