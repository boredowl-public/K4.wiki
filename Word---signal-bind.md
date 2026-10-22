# signal-bind

Register a statically defined packed struct instance as the receiver for an
application signal number.

### Stack notation

`( signum instance -- )`

The number must be in `0`–`65535`. The instance must already have allocated
non-payload `source` and `signum` parameters and a K4-defined `.received` method.
Binding the same number again replaces its receiver. Configuration belongs to
the REPL context; it does not install or replace interrupt handlers.

### Example

```forth
." value:u16" struct Value
0 parameter Value.source
0 parameter Value.signum
: Value.received _.value . ;
Value incoming
0x8080 incoming signal-bind
8 vector signal-run
true 8 ienable
```

The last two lines require the EDDIE runtime. Reserved system signals never enter
the application mailbox. Registrations are cleared when their objects are forgotten
or the interpreter restarts. Additional messages for an unregistered number are
consumed without a callback by `signal-run`.

See [Structs in K4](K4-Structs), [signal-unbind](Word---signal-unbind) and
[signal-run](Word---signal-run).
