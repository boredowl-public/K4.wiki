# I

Copy the current index of the nearest active counted loop to the data stack.

### Stack Notation

`( -- index )`

### Example

```k4
: count3 3 0 do I . loop ;
```

Executing `count3` prints `012`.

`I` reads the top loop index from the return stack without changing the loop. Using it without an active counted loop reports return-stack underflow.

### See also

[`J`](https://github.com/boredowl-public/K4/wiki/Word---J), [`-I`](https://github.com/boredowl-public/K4/wiki/Word----I), [`do`](https://github.com/boredowl-public/K4/wiki/Word---do), [`loop`](https://github.com/boredowl-public/K4/wiki/Word---loop)
