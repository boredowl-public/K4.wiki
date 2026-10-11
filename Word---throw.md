# throw

Consume an integer exception code. Zero does nothing; any non-zero value raises an exception and transfers control to the nearest active `try` handler, including one in a calling word. Without a handler, the REPL reports `Exception <code>` and recovers.

### Stack Notation

`code ->` for `0 throw`. A non-zero throw does not return normally.

### Example

```k4
: guarded try 7 throw catch 100 + endtry ;
guarded .   (* 107 *)
```

Use positive application codes to distinguish them from built-in failure code `-1`. A handler can use `throw` again to pass its received code to an outer handler. `abort`, `quit`, and Ctrl+C are not caught.

### See also

[K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions) explains stack restoration, built-in failures, nested handlers, rethrowing, early return, and interrupts.
