# default

Begin the fallback branch of a switch.

### Stack Notation

`( -- )`

### Syntax

```k4
default
    fallback-branch
endcase
```

The `default` branch executes only when no preceding `case` matches the selector. It performs no comparison and consumes no data-stack value.

A switch may contain at most one default. It must be the final branch, so no `case` may follow it. The branch must close with `endcase`.

### Example

```k4
: polarity switch
    -1 case ." Negative one" endcase
    1 case ." Positive one" endcase
    default ." Another value" endcase
endswitch ;
```

### See also

[`switch`](https://github.com/boredowl-public/K4/wiki/Word---switch), [`case`](https://github.com/boredowl-public/K4/wiki/Word---case), [`endcase`](https://github.com/boredowl-public/K4/wiki/Word---endcase), [`endswitch`](https://github.com/boredowl-public/K4/wiki/Word---endswitch), [Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures)
