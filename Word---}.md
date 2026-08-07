# }

Close the current K4 frame without returning values. The data-stack pointer is restored to its position before the frame's arguments, discarding the arguments, locals, and every working value created inside the frame.

An active frame is required.

### Stack Notation

`( frame-values -- )`

The caller's earlier stack contents, below the frame arguments, are preserved.

### Example

```k4
: print-and-consume 1 0 {
    1 () .
} ;

42 print-and-consume
```

The word prints `42` and returns no stack value.

### See also

[`K4 Frames`](https://github.com/boredowl-public/K4/wiki/K4-Frames), [`{`](https://github.com/boredowl-public/K4/wiki/Word---%7B), [`->}`](https://github.com/boredowl-public/K4/wiki/Word----(greater)%7D)
