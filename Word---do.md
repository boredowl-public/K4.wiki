# do

Begin a counted loop using a limit and starting index from the data stack. Close it with `loop` or `loop+`.

### Stack Notation

`( limit start -- )`

### Example

```k4
: count5 5 0 do I . loop ;
count5
```

This prints `01234`.

At run time, `do` transfers the limit and index to the return stack. The current implementation does not test the bounds before entering the body, so the body executes once even when `start` is already greater than or equal to `limit`.

`do` acts as a precedent word during compilation. Its intended use is inside a definition with a matching `loop` or `loop+`.

### See also

[`loop`](https://github.com/boredowl-public/K4/wiki/Word---loop), [`loop+`](https://github.com/boredowl-public/K4/wiki/Word---loop+), [`leave`](https://github.com/boredowl-public/K4/wiki/Word---leave), [`I`](https://github.com/boredowl-public/K4/wiki/Word---I)
