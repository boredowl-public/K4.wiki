# signal-

Consume the oldest application signal in the receive mailbox.

### Stack Notation

`->`

After this word returns, the payload address previously returned by `signal@` is no longer valid. If another signal is queued, the application-signal interrupt is scheduled again.

It is an error to call `signal-` when the mailbox is empty.

### See also

[`signal@`](https://github.com/boredowl-public/K4/wiki/Word---signal@), [`signal?`](https://github.com/boredowl-public/K4/wiki/Word---signal(question_mark)), [Signals](https://github.com/boredowl-public/K4/wiki/Signals).
