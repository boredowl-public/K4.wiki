# ->}

Close the current K4 frame and return values to its caller. Place the results on the working stack, push the result count, then execute `->}`. The word protects the selected values, removes the frame and its arguments, then restores the results to the caller's stack in their original order.

An active frame is required.

### Stack Notation

`( result-1 ... result-n n -- result-1 ... result-n )`

The stack on the right is the restored caller's stack, above any values that predated the frame call.

### Example

```k4
: bounds 1 0 {
    1 () 1 -
    1 () 1 +
    2 ->}
;

10 bounds
```

The call returns `9 11` in that order.

### See also

[`K4 Frames`](https://github.com/boredowl-public/K4/wiki/K4-Frames), [`{`](https://github.com/boredowl-public/K4/wiki/Word---%7B), [`}`](https://github.com/boredowl-public/K4/wiki/Word---%7D)
