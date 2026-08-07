# K4 Frames

Frames give a K4 word a private working area on the data stack. A frame has:

- arguments supplied by its caller;
- numbered local values reserved while the frame is active; and
- a protected working stack above those locals.

Closing the frame restores the caller's stack. A word can either discard its frame with `}` or return selected values with `->}`.

## Opening a frame

The general form is:

```k4
argument-values number-of-arguments number-of-locals {
    frame-words
}
```

For example, a word taking two arguments and reserving one local begins:

```k4
: example 2 1 {
    (* frame body *)
} ;
```

The argument and local counts are consumed by `{`. The argument values remain protected below the frame boundary, and the requested local slots are reserved immediately above them.

K4 supports nested frames. The implementation can hold up to `MAXPARAM` active frames, currently 32.

## Arguments

Arguments are numbered from 1. Argument 1 is the most recently pushed, rightmost argument at the call site.

```k4
: show-pair 2 0 {
    1 () . space
    2 () .
} ;

10 20 show-pair
```

This prints `20 10`.

`n ()` copies argument `n` onto the frame's working stack. It does not remove the protected argument. An index outside `1..number-of-arguments` produces an invalid frame-argument error.

## Locals

Locals are also numbered from 1:

- `value n #st` consumes `value` and stores it in local `n`.
- `n #ld` copies local `n` onto the working stack.

Local slots exist only until the frame closes. Initialise a local with `#st` before reading it; its initial implementation value is diagnostic and must not be treated as program data.

```k4
: doubled 1 1 {
    1 () 2 * 1 #st
    1 #ld 1 ->}
;

7 doubled
```

After `doubled`, the caller has `14` on its stack.

## Closing a frame

`}` closes the current frame without returning values. It removes:

- all argument values belonging to the frame;
- all local slots; and
- every temporary value left on the frame's working stack.

```k4
: consume 1 0 {
    1 () .
} ;
```

The closing `}` leaves no result for the caller.

To return a value, place it on the frame's working stack, push a result count of 1, then use `->}`:

```k4
: doubled 1 0 {
    1 () 2 *
    1 ->}
;
```

`10 doubled` returns `20`. `->}` temporarily protects the result, closes the frame, and restores it to the caller's stack.

The `->}` interface accepts a result count and is intended to support more than one result. In the current POSIX source, however, counts greater than 1 cause a runtime failure. Until that implementation fault is corrected, return one value per frame.

## Inspecting a frame

`{?` prints the active frame's argument and local counts and the current value of each argument and local. It does not change the data stack.

This is a diagnostic operation; use `stack` separately when the ordinary working-stack values are also needed.

## Frame words

| Word | Function |
| --- | --- |
| [`{`](https://github.com/boredowl-public/K4/wiki/Word---%7B) | Open a frame with declared argument and local counts. |
| [`}`](https://github.com/boredowl-public/K4/wiki/Word---%7D) | Close a frame and discard its contents. |
| [`->}`](https://github.com/boredowl-public/K4/wiki/Word----(greater)%7D) | Close a frame while returning selected values. |
| [`()`](https://github.com/boredowl-public/K4/wiki/Word---()) | Copy a numbered argument to the working stack. |
| [`#st`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)st) | Store a value in a numbered local. |
| [`#ld`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)ld) | Load a numbered local. |
| [`{?`](https://github.com/boredowl-public/K4/wiki/Word---%7B(question_mark)) | Print the current frame's arguments and locals. |
