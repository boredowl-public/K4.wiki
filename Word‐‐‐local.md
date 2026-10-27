# local

Declare names for the next frame's local slots:

```k4
: seven local temporary {
    7 |temporary #st
    |temporary #ld 1 ->}
;
seven
```

The result is 7. **`|temporary` pushes the slot number, not its value.** Use `#st` to store and `#ld` to fetch. Local slots are numbered from 1 in declaration order; initialise them before reading.

`local` consumes following name tokens during compilation or interpretation, not initial values from the data stack. Supply at least one new unqualified name and end the list with `{`. Names have a maximum of 13 characters, cannot contain `|`, and cannot be existing dictionary words or duplicates in the current declaration. An `arg` list, if present, must come first. Counts for `{` are supplied automatically.

See [Frames: named arguments and locals](K4-Frames#named-arguments-and-locals) for scope, lifetime and worked examples.
