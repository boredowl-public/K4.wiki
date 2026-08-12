# ed-row

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Push the zero-based row number that the next successful ed-insert will store. The counter begins at 0, increments after each successful insertion, and is unchanged by a failed insertion. ed-settings resets it only when the run number changes.

## Stack effect
( -- row )

## Example
    ." system-a" 1 ed-settings
    ed-row .                         (* 0 *)
    ." sensor-a" data-record ed-insert
    ed-row .                         (* 1 *)

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)