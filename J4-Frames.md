# J4 Frames

J4 frames provide scoped arguments and local variables for compiled words. They follow the K4 frame model, with one-based argument and local indexes.

## Opening a frame

Push the word's arguments, followed by the number of arguments and the number of locals, then execute `{`.

```text
<arguments> <nargs> <nlocals> { --
```

Argument 1 is the argument that was nearest the top of the stack when the frame opened. Locals start empty and are also numbered from 1.

## Accessing values

- `n ()` pushes argument `n`.
- `n #ld` pushes local `n`.
- `value n #st` stores `value` in local `n`.

Indexes are one-based. Using an invalid index, accessing a local before assigning it, or using a frame word without an open frame reports an error.

## Closing and returning

`}` closes the frame and discards values left above the frame's saved stack depth.

`n ->}` preserves the top `n` values, closes the frame, and pushes those values back in their original order.

## Example

```forth
: add-three
    3 0 {
        1 () 2 () + 3 () +
        1 ->}
;

10 20 30 add-three .
```

Because argument 1 is nearest TOS, the arguments are 30, 20, and 10. The example prints `60.0`.

Frames may be nested; each frame has its own arguments and locals.
