# -I

Push the difference between the nearest counted loop's limit and its current index.

### Stack Notation

`( -- limit-minus-index )`

### Example

```k4
: remaining 3 0 do -I . loop ;
```

Executing `remaining` prints `321`.

`-I` reads both values from the return stack without changing the loop. Using it without an active counted loop reports return-stack underflow.

### See also

[`I`](https://github.com/boredowl-public/K4/wiki/Word---I), [`-J`](https://github.com/boredowl-public/K4/wiki/Word----J), [`do`](https://github.com/boredowl-public/K4/wiki/Word---do), [`loop`](https://github.com/boredowl-public/K4/wiki/Word---loop)
