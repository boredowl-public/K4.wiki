# assert

Consume a Boolean condition. If it is true, continue execution with no other effect. If it is false, terminate the current execution.

### Stack Notation

`<bool> ->`

### Example

```k4
: positive 0 > assert ." value is positive" . ;
5 positive
```

The message is printed because the comparison is true. Passing zero or a negative value terminates execution at `assert`, so the message is not printed.

### See also

[`if`](https://github.com/boredowl-public/K4/wiki/Word---if), [`abort`](https://github.com/boredowl-public/K4/wiki/Word---abort)
