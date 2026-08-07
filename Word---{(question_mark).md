# {?

Print diagnostic information for the current K4 frame. The output contains the argument and local counts followed by each numbered argument and local value.

`{?` does not print ordinary working-stack values and does not change the data stack. If no frame is active, it prints `No Frame currently available.`

### Stack Notation

`( -- )`

### Example

```k4
: inspect-frame 2 1 {
    99 1 #st
    {?
} ;

10 20 inspect-frame
```

The diagnostic includes:

```text
Frame:
    2 args
        arg(1)=20
        arg(2)=10
    1 locals
        local(1)=99
```

### See also

[`K4 Frames`](https://github.com/boredowl-public/K4/wiki/K4-Frames), [`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack), [`()`](https://github.com/boredowl-public/K4/wiki/Word---()), [`#ld`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)ld), [`#st`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)st)
