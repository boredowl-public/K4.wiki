# J

Copy the current index of the next outer counted loop to the data stack.

### Stack Notation

`( -- outer-index )`

### Example

```k4
: pairs 2 0 do 2 0 do J . I . space loop loop ;
```

Executing `pairs` prints the index pairs `00 01 10 11 `.

`J` expects two nested active counted loops. It reads the outer index from the return stack without changing either loop; insufficient loop nesting reports return-stack underflow.

### See also

[`I`](https://github.com/boredowl-public/K4/wiki/Word---I), [`-J`](https://github.com/boredowl-public/K4/wiki/Word----J), [`do`](https://github.com/boredowl-public/K4/wiki/Word---do), [`loop`](https://github.com/boredowl-public/K4/wiki/Word---loop)
