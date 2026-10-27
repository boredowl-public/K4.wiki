# {

Open a K4 frame. The top two values specify the number of arguments and locals. `{` consumes those counts, protects the argument values below the new frame boundary, and reserves the requested local slots.

Argument 1 is the most recently pushed, rightmost argument. Locals are numbered from 1 and should be initialised with `#st` before use.

### Stack Notation

`( arguments number-of-arguments number-of-locals -- )`

Execution continues with an empty protected working stack inside the frame.

### Example

```k4
: difference 2 0 {
    2 () 1 () -
    1 ->}
;

10 3 difference
```

The call returns `7`: argument 1 is `3`, and argument 2 is `10`.

### See also

[`K4 Frames`](https://github.com/boredowl-public/K4/wiki/K4-Frames), [`}`](https://github.com/boredowl-public/K4/wiki/Word---%7D), [`->}`](https://github.com/boredowl-public/K4/wiki/Word----(greater)%7D), [`()`](https://github.com/boredowl-public/K4/wiki/Word---())

## Named frame symbols

Use `arg a b local temporary {` to derive the counts from named declarations instead of supplying them numerically. See [named arguments and locals](K4-Frames#named-arguments-and-locals).
