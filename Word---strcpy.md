# strcpy

Copy a null-terminated string from `source` to writable `destination`, including the terminating null.

K4 does not check the destination's capacity. The caller must ensure that it is large enough. Overlapping source and destination regions are not supported.

### Stack Notation

`( source destination -- )`

### Example

```k4
: copy-demo ." Kairos" $> strcpy $> .s ;
```

The compiled string literal is copied into `StringBuffer`, then printed.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`strapp`](https://github.com/boredowl-public/K4/wiki/Word---strapp), [`strip`](https://github.com/boredowl-public/K4/wiki/Word---strip), [`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater))
