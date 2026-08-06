# Signals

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

An arriving application signal is placed in a mailbox. `signal?` reports whether the mailbox contains a signal. `signal@` peeks at the oldest signal without removing it and returns its source, signal number, payload length and payload address.

The address returned by `signal@` points into the mailbox. It remains valid until `signal-` consumes that entry. Process or copy the payload before calling `signal-`; do not retain the address afterwards.

```
: handle-signal
    signal@    (* source signal-number length payload-address *)
    (* inspect the metadata and process or copy the payload here *)
    signal- ;  (* payload-address is invalid after this point *)
```

If more signals are queued after `signal-`, the application-signal interrupt is scheduled again. A full mailbox rejects a new signal rather than overwriting the entry currently available through `signal@`.

## Words

* [`signal`](https://github.com/boredowl-public/K4/wiki/Word---signal) — broadcast an application signal.
* [`tsignal`](https://github.com/boredowl-public/K4/wiki/Word---tsignal) — send an application signal to a logical address.
* [`signal?`](https://github.com/boredowl-public/K4/wiki/Word---signal(question_mark)) — test whether a signal is pending.
* [`signal@`](https://github.com/boredowl-public/K4/wiki/Word---signal@) — peek at the oldest signal.
* [`signal-`](https://github.com/boredowl-public/K4/wiki/Word---signal%E2%80%90(minus)) — consume the oldest signal.
