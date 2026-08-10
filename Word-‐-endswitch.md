# endswitch

Close a switch structure and release its selector.

### Stack Notation

`( -- )`

`endswitch` is the common destination after a matching `case` or `default` branch completes. It also runs directly when no case matches and the switch has no default.

The word removes the selector retained by its matching `switch`. It must pair with an open switch inside a compiled word.

### Example

```k4
: choose switch
    1 case 10 endcase
    2 case 20 endcase
endswitch ;
```

### See also

[`switch`](https://github.com/boredowl-public/K4/wiki/Word---switch), [`case`](https://github.com/boredowl-public/K4/wiki/Word---case), [`default`](https://github.com/boredowl-public/K4/wiki/Word---default), [`endcase`](https://github.com/boredowl-public/K4/wiki/Word---endcase), [Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures)
