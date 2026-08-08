# ifz

Begin a compiled conditional branch that executes when TOS is zero. Unlike `if`, `ifz` preserves the tested value on the data stack.

### Stack Notation

`( x -- x )`

### Example

```k4
: classify ifz ." zero" . else ." non-zero" . then ;
0 classify
```

This prints `zero0`. The final `.` demonstrates that the tested zero remains on the stack.

`ifz` is compile-only and must be closed by `then`, optionally with `else`. Internally it compiles `dup`, `zz`, and `=` before the conditional jump.

### See also

[`ifnz`](https://github.com/boredowl-public/K4/wiki/Word---ifnz), [`if`](https://github.com/boredowl-public/K4/wiki/Word---if), [`else`](https://github.com/boredowl-public/K4/wiki/Word---else), [`then`](https://github.com/boredowl-public/K4/wiki/Word---then), [`zz`](https://github.com/boredowl-public/K4/wiki/Word---zz)
