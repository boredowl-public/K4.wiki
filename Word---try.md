# try

Begin a protected body inside a compiled word. Records the current stack positions and establishes a handler for exceptions from the body or words it calls.

### Stack Notation

`( -- )` at entry. Compile-only; must be paired with `catch` and `endtry`.

### Example

```k4
: guarded try 7 throw catch 100 + endtry ;
guarded .   (* 107 *)
```

### See also

[K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions) explains stack restoration, built-in failures, nested handlers, rethrowing, early return, and interrupts.
