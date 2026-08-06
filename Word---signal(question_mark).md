# signal?

Report whether an application signal is waiting in the receive mailbox.

### Stack Notation

`-> <bool>`

The returned value is true when at least one application signal is pending. This word does not inspect or consume the signal.

### See also

[`signal@`](https://github.com/boredowl-public/K4/wiki/Word---signal@), [`signal-`](https://github.com/boredowl-public/K4/wiki/Word---signal%E2%80%90(minus)), [Signals](https://github.com/boredowl-public/K4/wiki/Signals).
