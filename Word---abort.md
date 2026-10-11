# abort

Stop the current K4 execution chain and clear both the data stack and return stack.

### Stack Notation

Data stack: `( ... -- )`

Return stack: `( R: ... -- )`

### Example

```k4
: stop 1 2 >r abort 999 ;
stop
stack
```

`abort` stops `stop` before `999` can execute. The following `stack` command reports an empty data stack, and the return stack has also been cleared.

Internally, `abort` sets the execution state to abort and resets the exception state of both stacks. Use `quit` when data-stack values must survive the aborted execution.

### See also

[`quit`](https://github.com/boredowl-public/K4/wiki/Word---quit), [`clear`](https://github.com/boredowl-public/K4/wiki/Word---clear), [`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack), [`rstack`](https://github.com/boredowl-public/K4/wiki/Word---rstack)

`abort` is not caught by `try ... catch ... endtry`. See [K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions).
