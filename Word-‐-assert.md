# assert

Consume a Boolean condition. If it is true, continue execution with no other effect. If it is false, raise a built-in runtime failure (exception code `-1`). An active `try` handler can catch it and read `Assert Failed` with `errmsg`; otherwise the current execution terminates.

### Stack Notation

`<bool> ->`

### Example

```k4
: positive 0 > assert ." value is positive" . ;
5 positive
```

The message is printed because the comparison is true. Passing zero or a negative value fails at `assert`, so the message is not printed. An enclosing `try` can handle that failure.

### See also

[`if`](https://github.com/boredowl-public/K4/wiki/Word---if), [`abort`](https://github.com/boredowl-public/K4/wiki/Word---abort)

See [K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions) for a caught assertion example.
