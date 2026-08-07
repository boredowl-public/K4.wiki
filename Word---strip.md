# strip

Remove leading and trailing whitespace from `source` and copy the result to `destination`. K4 treats space, tab, carriage return and newline as whitespace. Source and destination may be the same address.

The destination must have enough writable space for the result and terminating null.

### Stack Notation

`( source destination -- )`

### Example

```k4
."   K4 language   " dup strip
$> .s
```

Because the two addresses are identical, the string is stripped in place. The example prints `K4 language`.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`strlen`](https://github.com/boredowl-public/K4/wiki/Word---strlen), [`strcpy`](https://github.com/boredowl-public/K4/wiki/Word---strcpy)
