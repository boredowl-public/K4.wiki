# $!

Copy the current StringBuffer into recognised writable K4 string storage. `$!` consumes the destination address; StringBuffer itself is unchanged.

### Stack Notation

`( string-destination -- )`

The destination must be a string variable or another address K4 recognises as writable string space. A variable must have its string flag (`0x01`) set. An ordinary variable produces `Source is not a String variable`, and an unrecognised address produces `Destination is not string space`.

### Example

```k4
variable saved MAXSTR allotc
addr saved 1 flags drop

." K4 text" $@
saved $!
```

The first line creates storage for `saved`. The second marks it as a string variable. `$@` loads StringBuffer, and `saved $!` copies that content into the variable.

The implementation copies a full `MAXSTR`-sized region, so the destination must provide at least `MAXSTR` writable characters even when the current text is shorter.

### See also

[`$@`](https://github.com/boredowl-public/K4/wiki/Word---$@), [`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater)), [`$variable`](https://github.com/boredowl-public/K4/wiki/Word---$variable), [`flags`](https://github.com/boredowl-public/K4/wiki/Word---flags)
