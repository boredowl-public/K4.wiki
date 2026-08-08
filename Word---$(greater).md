# $>

Push the address of the shared StringBuffer. `$>` does not copy or change the buffer.

### Stack Notation

`( -- string-buffer-address )`

### Example

```k4
." K4 text" $@
$> .s
```

This prints the current StringBuffer content as a string.

The returned address refers to shared temporary storage, not an independent string. Later string parsing and words that write StringBuffer can change the content at that address. Use `$!` when the text must be copied to persistent writable storage.

### See also

[`$@`](https://github.com/boredowl-public/K4/wiki/Word---$@), [`$!`](https://github.com/boredowl-public/K4/wiki/Word---$!), [`*>`](https://github.com/boredowl-public/K4/wiki/Word---*(greater)), [`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling)
