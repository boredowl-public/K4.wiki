# switch

Begin selector-based conditional execution.

### Stack Notation

`( selector -- )`

### Syntax

```k4
selector switch
    value case
        matching-branch
    endcase
    default
        fallback-branch
    endcase
endswitch
```

`switch` consumes the selector and retains it until the matching `endswitch`. Each enclosed `case` compares its value with that selector. Switch structures may be nested.

If no case matches, execution reaches the optional `default` branch. If there is no default, the switch produces no branch result.

A switch must be used inside a compiled word and closed with `endswitch`. Returning from the word with `return` automatically removes switch state created by that word.

### Example

```k4
: describe switch
    1 case ." One" endcase
    2 case ." Two" endcase
    default ." Other" endcase
endswitch ;
```

### See also

[`case`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-case), [`default`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-default), [`endcase`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-endcase), [`endswitch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-endswitch), [`return`](https://github.com/boredowl-public/K4/wiki/Word---return), [Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures)
