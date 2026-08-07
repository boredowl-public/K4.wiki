# ->}

Close the current K4 frame and return a value to its caller. Place the result on the working stack, push a result count of 1, then execute `->}`. The word protects the result, removes the frame and its arguments, then restores the result to the caller's stack.

An active frame is required.

### Stack Notation

`( result 1 -- result )`

The stack on the right is the restored caller's stack, above any values that predated the frame call.

### Example

```k4
: doubled 1 0 {
    1 () 2 *
    1 ->}
;

10 doubled
```

The call returns `20`.

The interface accepts a result count and is intended to support multiple results. In the current POSIX source, counts greater than 1 cause a runtime failure. Until that implementation fault is corrected, use a count of 1.

### See also

[`K4 Frames`](https://github.com/boredowl-public/K4/wiki/K4-Frames), [`{`](https://github.com/boredowl-public/K4/wiki/Word---%7B), [`}`](https://github.com/boredowl-public/K4/wiki/Word---%7D)
