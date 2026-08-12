# persistself

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Restore the enclosing compiled word's self object from J4 persistent storage and register that word for later saving by persists. If no stored entry exists, the self object defaults to the number 0. persistself is compile-only and uses the compiled word's name as its persistence key. Supported persistent values are numbers, Booleans, Strings, and an empty value.

## Stack effect
( -- )

## Example
    : runnumber
        persistself
        if @self 1 + !self persists then
        @self
    ;

    false runnumber .
    true runnumber .

On first use, false runnumber returns the default value 0. true runnumber increments the value, saves it immediately, and returns the new value.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)