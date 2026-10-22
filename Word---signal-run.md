# signal-run

Dispatch one application-mailbox message to its registered packed struct receiver.
This word is installed by the shared EDDIE runtime at startup.

### Stack notation

`( -- )`

### Automatic use

After registering a receiver with `signal-bind`, install the dispatcher on the
appropriate vector:

```forth
8 vector signal-run
true 8 ienable
```

This handles the `0x8080`–`0x808F` group. Vector 3 is the fallback for other
application signals or unavailable group handlers. Existing vector handlers are
not replaced by registration itself.

The dispatcher validates and copies the payload, records the sender and signal
number in the receiver's `source` and `signum` parameters, releases the mailbox,
then invokes `.received` with stack effect `( -- )`.

Unknown signals are consumed without callbacks. A size mismatch consumes the
message and reports an error without changing the receiver. Handler errors occur
after release and do not discard the next message. An empty mailbox is a no-op;
a manually claimed head produces an error rather than being taken over.

It may also be called from foreground code. One call handles one available message
and schedules its successor. Nested calls during a handler are no-ops; the pending
head is scheduled again after the handler. Do not mix manual claims and automatic
dispatch on the same mailbox.

See [Structs in K4](K4-Structs#complete-receiver-example-static-metadata-and-automatic-dispatch),
[Signals](Signals), [signal-bind](Word---signal-bind) and
[signal-unbind](Word---signal-unbind).
