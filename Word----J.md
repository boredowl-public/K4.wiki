# -J

Push the difference between the next outer counted loop's limit and current index.

### Stack Notation

`( -- outer-limit-minus-index )`

### Example

```k4
: remaining-pairs 2 0 do 1 0 do -J . loop loop ;
```

Executing `remaining-pairs` prints `21`.

`-J` expects two nested active counted loops. It reads the outer limit and index without changing either loop; insufficient loop nesting reports return-stack underflow.

### See also

[`J`](https://github.com/boredowl-public/K4/wiki/Word---J), [`-I`](https://github.com/boredowl-public/K4/wiki/Word----I), [`do`](https://github.com/boredowl-public/K4/wiki/Word---do), [`loop`](https://github.com/boredowl-public/K4/wiki/Word---loop)
