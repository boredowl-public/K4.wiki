# errmsg

Push the message of the failure being handled as a string address. Built-in failures have code `-1`; explicit throws have the message `Exception <code>`. This word does not consume the exception code.

### Stack Notation

`-> string-address`.

### Example

```k4
: guarded try false assert catch drop errmsg .s endtry ;
guarded     (* prints Assert Failed *)
```

The string is copied into the shared system string buffer. Print or copy it before another operation overwrites that buffer.

### See also

[K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions) explains stack restoration, built-in failures, nested handlers, rethrowing, early return, and interrupts.
