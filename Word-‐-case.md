# case

Begin a switch branch when a value matches the current selector.

### Stack Notation

`( case-value -- )`

### Syntax

```k4
case-value case
    matching-branch
endcase
```

`case` consumes the case value and compares it with the selector retained by the nearest enclosing `switch`. If they are equal, the branch executes. Otherwise execution continues at the next `case`, `default`, or `endswitch`.

A completed matching branch does not fall through: `endcase` transfers control to the enclosing `endswitch`.

A case must be inside a switch, must close with `endcase`, and cannot follow a `default` branch.

### Example

```k4
: selected switch
    10 case ." Ten" endcase
    20 case ." Twenty" endcase
endswitch ;
```

### See also

[`switch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-switch), [`default`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-default), [`endcase`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-endcase), [`endswitch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-endswitch), [Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures)
