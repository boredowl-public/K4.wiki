# ifnz

Begin a compiled conditional branch that executes when TOS is non-zero. Unlike `if`, `ifnz` preserves the tested value on the data stack.

### Stack Notation

`( x -- x )`

### Example

```k4
: classify ifnz ." non-zero" . else ." zero" . then ;
7 classify
```

This prints `non-zero7`. The final `.` demonstrates that the tested value remains on the stack.

`ifnz` is compile-only and must be closed by `then`, optionally with `else`. Internally it compiles a comparison with the zero supplied by `zz`.

### See also

[`ifz`](https://github.com/boredowl-public/K4/wiki/Word---ifz), [`if`](https://github.com/boredowl-public/K4/wiki/Word---if), [`else`](https://github.com/boredowl-public/K4/wiki/Word---else), [`then`](https://github.com/boredowl-public/K4/wiki/Word---then), [`zz`](https://github.com/boredowl-public/K4/wiki/Word---zz)
