# leave

Arrange for the nearest active `do` loop to terminate at its next `loop` or `loop+` boundary.

### Stack Notation

`( -- )`

### Example

```k4
: first3 10 0 do I 3 = if leave else I . then loop ;
first3
```

This prints `012`.

`leave` changes the nearest loop index on the return stack to its limit. It does not jump immediately; code between `leave` and the closing loop word still executes, so it is normally placed in a conditional path arranged to avoid unwanted work.

Using `leave` without an active counted loop reports return-stack underflow.

### See also

[`do`](https://github.com/boredowl-public/K4/wiki/Word---do), [`loop`](https://github.com/boredowl-public/K4/wiki/Word---loop), [`loop+`](https://github.com/boredowl-public/K4/wiki/Word---loop+), [`I`](https://github.com/boredowl-public/K4/wiki/Word---I)
