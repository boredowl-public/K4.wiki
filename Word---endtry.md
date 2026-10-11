# endtry

Close a `try ... catch ... endtry` structure. Execution continues after this word when either the protected body succeeds or its handler finishes. It does not push or remove an exception code.

### Stack Notation

No additional data-stack effect. Compile-only; requires a matching `catch`.

### Example

```k4
: guarded try 7 throw catch 100 + endtry ;
guarded .   (* 107 *)
```

### See also

[K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions) explains stack restoration, built-in failures, nested handlers, rethrowing, early return, and interrupts.
