# stamp

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Assign the current epoch time in milliseconds to a J4 Record and return the same Record. New Records have a null timestamp and changing their fields does not stamp them. stamp is the only explicit J4 operation that assigns a timestamp.

## Stack effect
( record -- record )

## Example
    ." temperature,value" createRecord stamp

ExperimentalData and Environment insertion words also stamp an unstamped Record at insertion time. An existing timestamp is preserved.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)