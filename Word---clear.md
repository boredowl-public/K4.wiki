# clear

Remove every value from the K4 data stack and reset its exception state. The return stack is not changed.

### Stack Notation

`( ... -- )`

### Example

```k4
1 2 3
clear
stack
```

This reports `Stack Empty`.

Use `quit` to stop execution and clear only the return stack while preserving data-stack values, or `abort` to stop execution and clear both stacks.

### See also

[`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack), [`drop`](https://github.com/boredowl-public/K4/wiki/Word---drop), [`quit`](https://github.com/boredowl-public/K4/wiki/Word---quit), [`abort`](https://github.com/boredowl-public/K4/wiki/Word---abort)
