# roll

Move a selected data-stack value to TOS, shifting the values above it down by one position. The supplied depth is one-based after the depth itself has been removed: `1 roll` leaves the stack unchanged, `2 roll` moves the second value to TOS, and so on.

### Stack Notation

`( ... x_n x_(n-1) ... x_1 n -- ... x_(n-1) ... x_1 x_n )`

### Example

```k4
10 20 30 2 roll
stack
```

The resulting stack, from bottom to top, is `10 30 20`.

The depth must be at least one and must not exceed the number of available stack values. Excessive depths report stack underflow. The current implementation does not safely reject zero or negative depths, so they must not be supplied.

### See also

[`pick`](https://github.com/boredowl-public/K4/wiki/Word---pick), [`rot`](https://github.com/boredowl-public/K4/wiki/Word---rot), [`swap`](https://github.com/boredowl-public/K4/wiki/Word---swap), [`over`](https://github.com/boredowl-public/K4/wiki/Word---over)
