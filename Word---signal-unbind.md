# signal-unbind

Disable the receiver registration for one application signal number.

### Stack notation

`( signum -- )`

```forth
0x8080 signal-unbind
```

The number must be in `0`–`65535`. An unregistered number is a no-op. This leaves
the receiving object and vector configuration intact. Its registry record is
retained for reuse if the number is bound again. Configuration belongs to the REPL
context. `signal-run` consumes subsequent unregistered messages without callbacks.

See [signal-bind](Word---signal-bind) and [Structs in K4](K4-Structs).
