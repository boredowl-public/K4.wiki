# sreplace

Replace occurrences of one string within another string. `find` is replaced by `replacement` while copying `source` into `destination`.

`capacity` limits the generated result and may not exceed the implementation's `MAXREPLACESIZE`. The destination must have enough writable space. The operation does not push the destination address.

### Stack Notation

`( find replacement source destination capacity -- )`

### Example

```k4
: replace-demo
    ." cat" ." K4" ." the cat sat" $> MAXSTR sreplace
    $> .s
;
```

`replace-demo` writes and prints `the K4 sat` from `StringBuffer`.

### Current-source note

The temporary buffer is declared with `capacity` bytes. The current implementation can write its terminating null at index `capacity`, so callers should leave spare capacity and avoid results that exactly fill the limit.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`strloc`](https://github.com/boredowl-public/K4/wiki/Word---strloc), [`strcpy`](https://github.com/boredowl-public/K4/wiki/Word---strcpy), [`MAXSTR`](https://github.com/boredowl-public/K4/wiki/Word---MAXSTR)
