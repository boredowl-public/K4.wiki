# Signals

For local task notifications with `send` and `trap`, see [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks). These process-signal numbers are separate from application signal IDs and interrupt vector numbers.

Signals are numbered packets of binary data carried over K4 communications links such as USB, serial and CAN. Application signal numbers are separate from protocol signals used internally for text, blocks, discovery and interrupts.

## Sending application signals

`signal` broadcasts an application signal. `tsignal` sends one to a logical address. Both words take a signal number, payload length and payload address; `tsignal` additionally takes the destination logical address.

For example, this sends the four raw bytes of `rpm` to the host logical address (`0xfffe`) using application signal `0x0200`:

```
variable rpm
100 rpm store
: sendrpm 0xfffe 0x0200 4 rpm tsignal ;
```

Payload bytes are copied from memory without numeric conversion. ARM K4 targets therefore send a stored 32-bit integer in little-endian byte order.

## Receiving application signals

An arriving application signal is placed in a mailbox. `signal?` reports whether the mailbox contains a signal. `signal@` claims the oldest signal without removing it and returns its source, signal number, payload length and payload address.

The address returned by `signal@` points into the mailbox. It remains valid until `signal-` consumes that entry. Process or copy the payload before calling `signal-`; do not retain the address afterwards.

```
: handle-signal
    signal@    (* source signal-number length payload-address *)
    (* inspect the metadata and process or copy the payload here *)
    signal- ;  (* payload-address is invalid after this point *)
```

If more signals are queued after `signal-`, the application-signal interrupt is scheduled again. A full mailbox rejects a new signal rather than overwriting the entry currently available through `signal@`.

## Automatic reception into a struct

When the payload layout is known locally, register a struct instance with
`signal-bind` and install `signal-run` on its signal vector. The dispatcher checks
the size, copies the payload and metadata, releases the mailbox, then invokes the
instance's `.received` method. See [Structs in K4](K4-Structs) for complete setup,
error handling and lifetime rules.

Do not call `signal@`/`signal-` for that message inside `.received`: the dispatcher
already owns cleanup. Use either this automatic path or manual mailbox handling.

## Words

* [`signal`](https://github.com/boredowl-public/K4/wiki/Word---signal) — broadcast an application signal.
* [`tsignal`](https://github.com/boredowl-public/K4/wiki/Word---tsignal) — send an application signal to a logical address.
* [`signal?`](https://github.com/boredowl-public/K4/wiki/Word---signal(question_mark)) — test whether a signal is pending.
* [`signal@`](https://github.com/boredowl-public/K4/wiki/Word---signal@) — claim the oldest signal.
* [`signal-`](https://github.com/boredowl-public/K4/wiki/Word---signal%E2%80%90(minus)) — consume the oldest signal.

* [`signal-bind`](Word---signal-bind) — register a static-schema receiver.
* [`signal-unbind`](Word---signal-unbind) — disable a receiver registration.
* [`signal-run`](Word---signal-run) — dispatch a message automatically to its receiver.
