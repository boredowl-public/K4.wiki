# $@

Copy a recognised K4 string into the shared StringBuffer. `$@` consumes the source address and replaces the previous StringBuffer contents.

### Stack Notation

`( string-address -- )`

The source must be an address that K4 recognises as string storage, such as a string literal, a string variable, or a system string buffer. An unrecognised address produces `Source is not string space`.

### Example

```k4
." K4 text" $@
$> .s
```

`$@` copies `K4 text` to StringBuffer. `$>` then supplies its address and `.s` prints the stored text.

The copy is limited to `MAXSTR` characters. StringBuffer is shared working storage and can be overwritten by later string parsing or string operations.

### See also

[`$!`](https://github.com/boredowl-public/K4/wiki/Word---$!), [`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater)), [`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling)
