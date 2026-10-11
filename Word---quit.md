# quit

Stop the current K4 execution chain, clear the return stack, and return control to the input-processing level. Values already on the data stack are preserved.

### Stack Notation

Data stack: `( x1 ... xn -- x1 ... xn )`

Return stack: `( R: ... -- )`

### Example

```k4
: stop 1 >r quit 999 ;
123 stop
stack
```

`quit` stops `stop` before `999` can be executed. The return stack is cleared, while the following `stack` command shows that `123` remains on the data stack.

Internally, `quit` sets the K4 execution state to abort, resets the return-stack exception state, and empties the return stack. It does not reset or empty the data stack.

Use `abort` when both the data stack and return stack must be cleared.

### See also

[`abort`](https://github.com/boredowl-public/K4/wiki/Word---abort), [`clear`](https://github.com/boredowl-public/K4/wiki/Word---clear), [`rstack`](https://github.com/boredowl-public/K4/wiki/Word---rstack), [`>r`](https://github.com/boredowl-public/K4/wiki/Word---(greater)r), [`r<`](https://github.com/boredowl-public/K4/wiki/Word---r(less))

`quit` is not caught by `try ... catch ... endtry`. See [K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions).
