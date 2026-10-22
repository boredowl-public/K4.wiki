# signal@

Claim the oldest application signal in the receive mailbox without consuming it.

### Stack Notation

`-> <source> <signal-number> <length> <payload-address>`

The payload address points directly into the current mailbox entry. It remains valid until `signal-` consumes that entry. Process or copy the payload before calling `signal-`, and do not retain the address afterwards. A second `signal@` before `signal-` reports that the signal is already claimed.

It is an error to call `signal@` when the mailbox is empty. Within a signal-vector handler, the head must belong to that vector.

### Example

```
: handle-signal
    signal@    (* source signal-number length payload-address *)
    (* inspect the metadata and process or copy the payload here *)
    signal- ;  (* payload-address is invalid after this point *)
```

### See also

[`signal?`](https://github.com/boredowl-public/K4/wiki/Word---signal(question_mark)), [`signal-`](https://github.com/boredowl-public/K4/wiki/Word---signal%E2%80%90(minus)), [Signals](https://github.com/boredowl-public/K4/wiki/Signals).
