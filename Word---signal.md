# signal

Broadcast an application signal.

### Stack Notation

`<signal-number> <length> <payload-address> ->`

`length` is the number of bytes copied from `payload-address`. A zero-length payload may use address zero. The maximum payload length is target dependent.

### Example

```
variable rpm
100 rpm store
0x0200 4 rpm signal
```

### See also

[`tsignal`](https://github.com/boredowl-public/K4/wiki/Word---tsignal), [`signal?`](https://github.com/boredowl-public/K4/wiki/Word---signal(question_mark)), [Signals](https://github.com/boredowl-public/K4/wiki/Signals).
