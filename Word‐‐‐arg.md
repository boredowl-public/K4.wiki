# arg

Declare names for the next frame's arguments:

```k4
: difference arg left right {
    |left |right - 1 ->}
;
10 3 difference
```

The result is 7. Names are in stack order: the last declared argument is the topmost argument, numeric slot 1. `|name` copies its value; no `()` is needed. `{` receives its counts automatically.

`arg` consumes following name tokens during compilation or interpretation, not argument values from the data stack. Supply at least one new unqualified name, ending the list with `{` or `local`. Names have a maximum of 13 characters, cannot contain `|`, and cannot be existing dictionary words. Only the innermost frame's symbols are accessible.

See [Frames: named arguments and locals](K4-Frames#named-arguments-and-locals) for scope, lifetime, numeric equivalents and worked examples.
