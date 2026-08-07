# strapp

Append `source` to the end of the null-terminated string at writable `destination`. A new terminating null is written after the appended text.

K4 does not check the destination's capacity. The caller must provide enough space for its original contents, the source, and the terminating null.

### Stack Notation

`( source destination -- )`

### Example

```k4
: append-demo
    ." K4" $> strcpy
    ." language" $> strapp
    $> .s
;
```

The example prints `K4 language`.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`strcpy`](https://github.com/boredowl-public/K4/wiki/Word---strcpy), [`strlen`](https://github.com/boredowl-public/K4/wiki/Word---strlen), [`MAXSTR`](https://github.com/boredowl-public/K4/wiki/Word---MAXSTR)
