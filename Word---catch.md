# catch

End the protected body and begin its exception handler. Normal execution skips the handler. On an exception, K4 restores the stack positions saved by `try`, pushes the exception code, and enters the code immediately after `catch`.

### Stack Notation

Handler entry: `saved-data-stack -> saved-data-stack code`. Compile-only.

### Example

```k4
: guarded try 7 throw catch 100 + endtry ;
guarded .   (* 107 *)
```

### See also

[K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions) explains stack restoration, built-in failures, nested handlers, rethrowing, early return, and interrupts.
