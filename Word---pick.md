# pick

Copy a selected data-stack value to TOS without removing the original. The supplied depth is one-based after the depth itself has been removed: `1 pick` duplicates TOS, `2 pick` copies the next value, and so on.

### Stack Notation

`( ... x_n ... x_1 n -- ... x_n ... x_1 x_n )`

### Example

```k4
10 20 30 2 pick
stack
```

The resulting stack, from bottom to top, is `10 20 30 20`.

The depth must be at least one and must not exceed the number of available stack values. Otherwise K4 reports stack underflow.

### See also

[`roll`](https://github.com/boredowl-public/K4/wiki/Word---roll), [`over`](https://github.com/boredowl-public/K4/wiki/Word---over), [`dup`](https://github.com/boredowl-public/K4/wiki/Word---dup), [`rot`](https://github.com/boredowl-public/K4/wiki/Word---rot)
