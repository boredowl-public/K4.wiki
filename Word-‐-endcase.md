# endcase

Close a case or default branch.

### Stack Notation

`( -- )`

When a matching `case` or a `default` branch reaches `endcase`, execution transfers to the enclosing `endswitch`. This gives switch branches implicit non-fall-through behaviour.

For an unmatched case, execution bypasses its body and resumes immediately after that case's `endcase`.

`endcase` must pair with an open `case` or `default` inside a compiled switch structure.

### Example

```k4
: example switch
    1 case 100 endcase
    default 200 endcase
endswitch ;
```

### See also

[`switch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-switch), [`case`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-case), [`default`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-default), [`endswitch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-endswitch), [Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures)
