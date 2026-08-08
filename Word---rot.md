# rot

Rotate the top three data-stack values, moving the third value to TOS.

### Stack Notation

`( a b c -- b c a )`

### Example

```k4
1 2 3 rot
stack
```

The resulting stack, from bottom to top, is `2 3 1`.

At least three values must be present or K4 reports stack underflow.

### See also

[`roll`](https://github.com/boredowl-public/K4/wiki/Word---roll), [`pick`](https://github.com/boredowl-public/K4/wiki/Word---pick), [`swap`](https://github.com/boredowl-public/K4/wiki/Word---swap), [`over`](https://github.com/boredowl-public/K4/wiki/Word---over)
